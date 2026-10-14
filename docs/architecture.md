# 데이터 아키텍처

## 구현 범위

- 하나의 PostgreSQL DB 안에서 운영과 개인화를 별도 스키마로 분리합니다.
- 원본은 14개 논리 테이블의 CSV입니다. 전체 배치는 CSV 14개, 증분 초기화는 스냅샷 CSV 13개, 증분/정정은 날짜별 `content_usage` 파티션을 사용합니다. 로컬은 생성 파일을 직접 읽고 AWS에서는 S3를 원본 저장소로 사용합니다.
- CSV는 배치 세션의 임시 staging에만 적재되고 트랜잭션 종료 시 삭제됩니다.
- AWS 실행 코드는 한 Lambda에서 같은 파이프라인으로 운영·개인화를 함께 처리합니다. 두 영역은 같은 배치 트랜잭션, advisory lock과 `content_usage_daily` 워터마크를 공유하며, n8n workflow와 조회 계정은 분리하도록 구성합니다.
- 현재 요금제만 사용하며 요금제 이력 스냅샷은 만들지 않습니다.
- `subscription_start_date <= 기준일`을 가입자로 정의합니다. 취소는 없다고 가정합니다.
- 사용량은 `usage_date >= subscription_start_date`인 행만 DW에 적재합니다. 가입일 이전
  원본 행은 S3/임시 staging에서 삭제하지 않고 DW 적재 대상에서만 제외합니다.
- 개인화는 category/detail 상세 사용량을 유지하고, 운영은 detail을 제외한 category 사용량을 집계합니다.

전체 적재 상한, 현재 상태의 유지 시점, 실패·재실행 경계는 [파이프라인 규칙](../pipeline/README.md)을 기준으로 합니다.

## 흐름

```text
로컬 CSV 또는 S3 CSV (스냅샷 13개 + 콘텐츠 사용량)
  → 공통 실행 파이프라인 (AWS: 한 Lambda → PowerShell → psql)
  → pg_temp staging
    ├─ 운영 변환: 연결 키 HMAC·category 집계 → dw_operations → dm_operations
    │                                                       → ai_operations → n8n_operations
    └─ 개인화 변환: user_id·name·detail 유지 → dw_personalization → dm_personalization
                                                            → ai_personalization → n8n_personalization
```

초기화는 스냅샷만 적재하고, 이후 콘텐츠 사용량을 날짜별로 추가하거나 정정합니다.
두 영역의 변환·품질 검사가 모두 성공하면 배치를 커밋하고 증분 워터마크를 갱신합니다.
공통 상품·할인·정책 마스터는 `db/transform/common/010_load_master.sql`이 두 DW에
각각 적재합니다. 별도 `dw_common` 스키마는 만들지 않습니다.

## DW

두 DW 모두 `users`, `families`, `bundle_discount_compositions`, `plans`, `age_benefits`,
`plan_age_benefits`, `additional_services`, `plan_benefits`, `discounts`,
`internet_bundle_discount_rules`, `premium_family_discount_rules`, `user_discounts`,
`user_services`, `content_usage`의 14개 논리 테이블을 가집니다.

운영 DW는 이름을 저장하지 않고 연결 가능한 ID를 용도별 HMAC 키로 바꿉니다. 나이는
연령대로 바꾸고 사용량 detail은 category로 합산합니다. 개인화 DW는 `user_id`, `name`,
category와 detail을 유지합니다.

## DM과 조회 데이터

운영 DM에서는 현재 가입자 수, 일/월 사용량, 요금제·연령대·category 세그먼트, 가명 고객
사용량, 가족결합, 서비스, 할인을 조회할 수 있습니다.

개인화 DM에서는 고객 이름과 현재 요금제, 한 달의 일별 사용량, 일별 월 누적, 선택 일자의
category/detail, 월 category/detail, 선택 서비스 관련 detail, 최근 7일·30일, 가족·할인·서비스
상태를 조회할 수 있습니다.

Star Schema는 조인 경로와 grain을 고정해 쿼리를 단순하게 만들고 집계 테이블로 읽는 행 수를
줄입니다. 속도는 Star라는 이름 자체보다 정확한 grain, 인덱스, 일/월 사전 집계에서 나옵니다.
대용량 상세 행은 DW에 한 번만 저장하고 DM 상세 Fact는 View로 연결합니다.

운영 002·005는 `ai_operations.v_customer_monthly_usage_filtered_preagg`를 통해
월 키 기간 필터 → 숫자 고객·월 합산 → 고객·날짜 차원 조인 순서로 조회합니다.
기초 fact는 고객·월·카테고리 단위이고 이 뷰는 고객·월 단위입니다.
일반 뷰여서 별도 저장·갱신 없이 현재 DM을 조회 때 계산합니다.
[130 마이그레이션](../db/schema/130_install_operations_monthly_preagg_view.sql)은
전체·초기화·증분/정정 파이프라인의 스키마 구성에 포함됩니다.
Lambda도 같은 SQL을 사용하므로 새 DB에 뷰·운영 조회 권한을 구성합니다.
기존 DB에는 데이터 재적재 없이 직접 적용할 수도 있습니다. 적재·정정 로직은 그대로 사용합니다.

## 이름 처리

`dm_personalization.dim_customer`와 개인화 AI View에 `user_id`, `name`을 함께 둡니다. 따라서
이름을 얻기 위한 별도 후속 쿼리는 필요 없습니다. 운영 AI View에는 이름과 원본 user_id가
없습니다.

## 추천 처리

추천 Feature 또는 추천 결과 테이블은 만들지 않습니다. 데이터베이스는 현재 요금제, 최근
7일·30일, 당월 사용량, category/detail, 선택 혜택과 후보 요금제 데이터를 반환합니다. AI가
고정 쿼리 결과를 분석해 추천합니다.

## 계정과 공개 RDS

- `n8n_operations`: `ai_operations` View와 `dw_operations` 공개 마스터 8개 SELECT
- `n8n_personalization`: `ai_personalization` View와 `dw_personalization` 공개 마스터 8개 SELECT
- 공개 마스터: `plans`, `age_benefits`, `plan_age_benefits`, `additional_services`,
  `plan_benefits`, `discounts`, `internet_bundle_discount_rules`, `premium_family_discount_rules`
- 고객·가족·사용량 DW와 DM 기본 객체의 직접 조회 및 DW/DM 쓰기 권한 없음
- 공개 마스터 권한은 [080 마이그레이션](../db/schema/080_grant_public_master_read.sql)으로
  각 조회 역할에 부여하며, 새 테이블에 자동으로 확대하지 않음
- 비밀번호는 n8n credential 또는 비밀 관리 도구에서 설정하고 저장소에 기록하지 않음
- 외부 n8n 접속용 RDS Security Group의 5432 인바운드는 해당 고정 공인 IP `/32`로 제한
- `0.0.0.0/0` 금지, TLS 사용, 관리자 계정을 n8n에 사용하지 않음

Lambda 접속은 [AWS 가이드](guides/aws-deployment.md#3-네트워크와-권한)의 VPC·보안 그룹 경로를 사용합니다.

## 구현과 실행 문서

- [DB 계층과 객체](../db/README.md)
- [배치 실행·날짜·재실행 규칙](../pipeline/README.md)
- [Lambda 구성과 검증](../deploy/README.md)
- [n8n 조회 계약](integration/n8n-fixed-query-contract.md)
