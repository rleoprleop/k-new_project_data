# 합성 통신 데이터 생성기

사용자·요금제·사용량·혜택·가족결합 데이터를 만들어 파이프라인의 입력 CSV를 준비합니다. 난수 시드와 기준일을 고정하면 같은 조건의 데이터를 재현할 수 있습니다. 실제 고객 정보는 사용하지 않습니다.

## 입력과 결과

입력은 생성할 사용자 수, 사용 기간, 기준일과 난수 시드입니다. 요금제와 정책 마스터, 연령·가족·사용량 분포 규칙은 생성기 내부에 정의되어 있습니다.

| 출력 | 용도 |
| --- | --- |
| `data/generated/` | 파이프라인 입력과 생성 결과 검증에 사용하는 원본 CSV |
| `data/generated_analysis/` | 이름을 제외하고 연결 키를 가명화한 선택적 분석 CSV |

파이프라인은 원본 CSV를 읽습니다. 분석용 CSV는 별도 분석을 위한 출력이며 DW/DM 적재에 사용하지 않습니다. 두 출력은 모두 Git에서 제외됩니다.

출력은 사용자·가족·결합 구성, 요금제·혜택·할인 정책, 고객 할인·서비스, 콘텐츠 사용량 등 14개 논리 테이블로 구성됩니다.

## 생성 분포

다음은 코드에 정의된 합성 분포 가정입니다. 실제 생성 비율은 seed와 사용자 구성에 따라 달라집니다.

| 항목 | 생성 기준 |
| --- | --- |
| 연령 | 인구추계에 이동통신 가입 가중치를 적용하고, 가족은 부모·자녀 등의 연령 관계를 반영 |
| 성별 | F/M 동일 확률로 추출 |
| 가족 소속 | 전체 사용자의 약 56%를 가족 소속으로, 나머지를 독립 사용자로 생성 |
| 사용량 | 초저·저·중·고·초고 사용량 5개 프로필을 연령·직업별 가중치로 배정 |
| 요금제 | 사용량·지출 성향·혜택 적합도로 배정하고, 기본 20%를 비최적 사례 목표로 설정 |
| 인터넷 그룹 | `BASIC_ESSENCE_PREMIUM` 75%, `SLIM` 25% 추출 가중치 |

연령·직업별 확률, 가족 형태와 결합 시나리오의 상세 표는 [생성 상세 사양](../docs/data/generation-spec.md#2-생성-기준과-합성-가정)에 있습니다.

테이블별 행 수와 가족결합 분포는 [예시 데이터(1,000명·90일)](../docs/data/raw-data-schema.md#21-예시-데이터)에서 볼 수 있습니다.

## 폴더 구성

| 경로 | 역할 |
| --- | --- |
| `src/kt_synthetic_data_generator.py` | 정책 마스터와 합성 규칙 적용, 검증, CSV 저장 |
| `scripts/check_distribution.py` | 저장된 원본 CSV의 컬럼·관계·분포 검증 |
| `requirements.txt` | 생성과 검증에 필요한 Python 패키지 |
| `data/` | 생성 데이터 저장 위치 |

## 생성과 검증

저장소 루트에서 Python 가상환경을 활성화하고 의존성을 설치한 뒤 실행합니다. 환경 준비부터 DB 검증까지는 [로컬 실행 가이드](../docs/guides/local-run.md)를 참고합니다.

```powershell
python generator/src/kt_synthetic_data_generator.py `
  --reference-date 2026-09-29 `
  --usage-through-date 2026-09-28 `
  --content-usage-layout single `
  --no-analysis-output
python generator/scripts/check_distribution.py
```

위 명령은 재현용 예시이며 사용자 1,000명·90일·seed 3의 기본값을 사용합니다. 사용량 기간은 `2026-07-01`~`2026-09-28`입니다. 기본 출력 폴더의 기존 파일을 교체하므로 보존이 필요한 입력은 먼저 별도로 보관합니다.

생성기는 내부 관계와 정책 검증을 수행합니다. `check_distribution.py`는 `data/generated/`의 단일 사용량 파일을 우선하며, 없으면 직접 날짜 파티션을 검사합니다. 다른 출력 폴더나 정정 파일은 별도로 검사합니다. 일부 컬럼·FK 검사는 결과를 출력만 하므로 검사표의 누락·False 항목도 확인합니다.

## 출력 방식을 고르기

| `--content-usage-layout` | 저장 방식 | 사용할 파이프라인 |
| --- | --- | --- |
| `single` | 스냅샷 13개와 단일 `content_usage.csv` | 전체 배치 |
| `daily` | 스냅샷 13개와 날짜별 사용량 파티션 | 증분 초기화 → 증분/정정 |
| `both` | 단일 파일과 날짜별 파티션을 함께 저장 | 두 방식 모두 가능 |

일별 파일 경로는 `data/generated/raw/content_usage/event_date=YYYY-MM-DD/part-000.csv`입니다. 저장을 수행하는 `daily` 실행에 `--no-analysis-output`을 지정하면 사용자 묶음별로 파일에 이어 씁니다. `both`, 분석 출력 활성화, `--no-save`에서는 이 스트리밍 경로를 사용하지 않습니다. 전체 콘텐츠 상세 행을 메모리에 보관하지 않지만 내부 일별 총사용량은 메모리에 생성합니다. 생성 규칙과 난수 순서는 단일 파일 방식과 같습니다.

`single`은 기존 날짜 파티션을 제거하고, `daily`는 기존 단일 사용량 파일을 제거합니다. `daily`/`both`의 날짜 파티션은 새 결과로 교체합니다. 분석 출력은 기본 활성화되며 항상 단일 CSV 14개와 매니페스트를 만듭니다. `--no-analysis-output`은 기존 분석 파일을 유지하므로 원본과 분석 폴더가 서로 다른 실행 결과일 수 있습니다.

## 주요 옵션

| 옵션 | 코드 기본값 | 의미·범위 |
| --- | --- | --- |
| `--n-users` | `1000` | 사용자 수, 최소 10명 |
| `--n-days` | `90` | 출력할 일수, 최소 1일 |
| `--reference-date` | `2026-09-15` | 고객·혜택 상태의 기준일 |
| `--usage-through-date` | 기준일 전날 | 마지막 사용량 날짜 |
| `--seed` | `3` | 난수 시드 |
| `--suboptimal-ratio` | `0.20` | 의도적 비최적 사례 목표 비율, `0`~`0.8` |
| `--output-dir` | `generator/data/generated/` | 원본 출력 위치. 기본 경로는 스크립트 위치 기준 |
| `--content-usage-layout` | `single` | `single`, `daily`, `both` |
| `--content-user-batch-size` | `100` | 스트리밍 쓰기의 사용자 버퍼 크기, 최소 1명 |
| `--analysis-output-dir` | `generator/data/generated_analysis/` | 분석 출력 위치. 원본 출력 위치와 달라야 함 |
| `--analysis-pseudonymization-key` | 환경 변수, 없으면 합성 전용 키 | 분석 키 생성에 사용. 비밀값은 환경 변수로 전달 |
| `--no-analysis-output` | 미지정 | 분석 출력 생략, 기존 분석 파일은 유지 |
| `--no-save` | 미지정 | 생성·검증만 수행하고 두 출력 모두 저장 생략 |

사용량 시작일은 `usage-through-date - (n-days - 1)일`이며 양 끝 날짜를 포함합니다. 옵션을 생략한 기본 실행의 기간은 `2026-06-17`~`2026-09-14`입니다. 가입일 이전 원본 사용량도 생성하며 DB 적재 시 필터링합니다. 같은 옵션의 재현에는 Python·패키지 버전과 Faker 사용 여부도 맞춥니다.

분석용 출력의 HMAC 키는 `KT_ND_ANALYSIS_PSEUDONYMIZATION_KEY`로 전달할 수 있습니다. 합성 기본키와 가명화 규칙은 [생성 상세 사양](../docs/data/generation-spec.md)을 참고합니다. 고객 상태 기준일과 사용량 종료일을 분리하면 미래 날짜의 합성 파티션도 미리 만들 수 있지만, Lambda는 오늘(KST)과 미래 사용량의 적재를 허용하지 않습니다.

## 상세 문서

- [생성 규칙과 합성 분포](../docs/data/generation-spec.md)
- [원본 CSV의 컬럼과 관계](../docs/data/raw-data-schema.md)
- [가명화 분석 CSV의 변환](../docs/data/analysis-data-schema.md)
- [적재 방식과 재실행 규칙](../pipeline/README.md)
