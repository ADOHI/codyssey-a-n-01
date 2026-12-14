# A-N-01 동료평가 문항별 가이드

코디세이 A-N-01 동료평가의 14개 문항을 순서대로 정리했다. 각 문항의 인용문은 구두 답변 예시다. 바로 아래 링크에서 해당 기록을 열 수 있다. 코드나 숫자의 근거를 더 물으면 **코드와 자세한 근거**를 펼친다. 구현에 AI를 사용했고, 직접 한 작업은 실제 경험대로 설명한다.

**프로젝트 한 문장** · 장면 브리프와 버전별 설정으로 Pillow 후보 18장을 만들고, 자동 검사와 이미지 검수 기록을 합쳐 장면마다 최종 카드 한 장씩을 고른다.

## 기능 동작 검증

### 1. 장면 브리프 6건과 프롬프트 세 버전은 어디에 있나요?

> 프롬프트 세 개는 `prompts/` 폴더의 `v1.txt`, `v2.txt`, `v3.txt`입니다. 각 파일에서 `[render]` 아래를 보면 v1은 외곽선이 0이고 v2는 4픽셀입니다. 필수 아이콘이 배경에서 더 잘 보이도록 바꾼 겁니다. v3는 여기에 왼쪽 위 조명과 종이 질감을 더했습니다. 변경 이유는 같은 폴더의 `CHANGES.md`에 있습니다.
>
> 장면 6개의 요구사항은 `fixtures/t01_briefs.json`에 있습니다. 예를 들어 `scene_04`를 보면 장면 이름은 사막 관측소, 중심 도형은 아치입니다. 필수 요소인 망원경과 돔은 삼각형과 원으로 표시하고, 실제 로고와 워터마크는 금지합니다. 그 아래에 색상·조명·구도·재질 규칙까지 있습니다.

**보여 줄 것** · [v1 설정](../prompts/v1.txt#L3-L7) · [v2 설정](../prompts/v2.txt#L3-L7) · [v3 설정](../prompts/v3.txt#L3-L8) · [장면 브리프](../fixtures/t01_briefs.json) · [버전별 변경표](../prompts/CHANGES.md#L3-L9).

<details>
<summary>코드와 자세한 근거</summary>

| 화면에서 짚을 값 | [v1](../prompts/v1.txt#L3-L7) | [v2](../prompts/v2.txt#L3-L7) | [v3](../prompts/v3.txt#L3-L8) |
| --- | --- | --- | --- |
| 대비와 외곽선 | `contrast=1.0`, `outline_px=0` | `contrast=1.16`, `outline_px=4` | v2와 동일 |
| 조명과 질감 | `light=none`, `grain=dots` | v1과 동일 | `light=top_left`, `grain=paper`, `noise_count=14000` |

[사막 관측소 브리프](../fixtures/t01_briefs.json#L60-L75)를 열면 `#492D3B`·`#FAC58C`, 중심 아치, 망원경 삼각형과 돔 원이 한 화면에 나온다. 세 버전에서 바뀐 이유는 [변경표](../prompts/CHANGES.md#L3-L9)의 해당 행을 보여 준다.

- **화면에서 보여 줄 것** · [브리프](../fixtures/t01_briefs.json)에서 `scene_04`를 찾는다. `purpose`는 장면의 목적과 그리기 설정을 묶고, `required_elements`의 망원경·관측 돔은 각각 삼각형·원으로 그려진다. [v1](../prompts/v1.txt), [v2](../prompts/v2.txt), [v3](../prompts/v3.txt)의 `[render]` 아래와 [변경 이력](../prompts/CHANGES.md)을 비교한다.
- **코드 설명** · [`briefs_check()`](../scripts/validate_t01_package.py#L22-L39)는 장면마다 `scene_id`, `purpose`, `required_elements`, `forbidden_elements`, `style_rules`가 있는지 확인한다. [`prompts_check()`](../scripts/validate_t01_package.py#L42-L49)의 두 반복문은 세 버전과 여섯 장면을 조합해 템플릿을 18번 확인한다. [파서의 변수 검증](../scripts/t01.py#L87-L91)은 브리프에 없는 변수를 거부한다. v3 사본에서 `{theme}`을 `{weather}`로 바꿔 실행했을 때 오류가 나는 것도 확인했다.

</details>

### 2. 후보 PNG 18장과 매니페스트 18건은 어떻게 대응하나요?

> PNG 한 장마다 생성 목록인 매니페스트에 기록이 하나씩 있습니다. 6개 장면에 3개 버전씩이어서 파일도 18개, 기록도 18건입니다. 예를 들어 `scene_04__prompt_v3` 기록의 `filename`을 따라가면 같은 이름의 사막 관측소 v3 PNG가 열립니다.
>
> 이 기록에는 장면과 버전, 모델 `public-mock-v1`, 시드 `4143`, 생성 시각, 출처와 라이선스가 들어 있습니다. 이 후보에는 미리 넣어 둔 오류가 없어서 `expected_sample_issue`가 `null`입니다. 검증기는 이름이 중복되거나 빠졌는지 확인하고, 폴더의 실제 파일명까지 목록과 대조합니다.

**보여 줄 것** · [사막 관측소 v3의 생성 기록](../fixtures/t01_candidates_manifest.json#L134-L145)에서 `asset_id`와 `filename`을 읽고 [같은 이름의 PNG](../fixtures/t01_candidates/scene_04__prompt_v3.png)를 엽니다. 전체 수량은 [검증 로그 3번째 줄](validation.txt#L3)에서 확인합니다.

<details>
<summary>코드와 자세한 근거</summary>

**화면에서 짚기** · `asset_id`는 `scene_04__prompt_v3`, `filename`은 끝에 `.png`가 붙은 경로, `seed_or_request_id`는 `4143`이다. 아래쪽의 `source`는 `public_procedural_rule`, `license`는 `CC0-1.0`, `expected_sample_issue`는 `null`이다. 전체 18건이 일대일인 증거는 [검증 출력의 3번째 줄](validation.txt#L3)에서 보여 준다.

- **화면에서 보여 줄 것** · [후보 폴더](../fixtures/t01_candidates/)에서 [사막 관측소 v3 PNG](../fixtures/t01_candidates/scene_04__prompt_v3.png)를 열고, [매니페스트](../fixtures/t01_candidates_manifest.json)에서 같은 ID를 찾는다. 이 행에 장면, 버전, 상대 파일 경로, 모델, 시드 또는 요청 ID, 생성 시각, 출처, 라이선스, 예시 오류가 기록된다. 사막 관측소 v3의 시드는 `4143`이고 예시 오류는 `null`이다.
- **코드 설명** · [`ASSETS`와 경로 상수](../scripts/t01.py#L8-L23)가 후보 ID 형식을 정한다. [생성기의 파일·목록 저장부](../scripts/generate_t01_public_samples.py#L263-L283)가 PNG와 메타데이터를 함께 남긴다. [`load_manifest()`](../scripts/t01.py#L68-L76)는 후보 ID에 맞는 장면·버전·파일 경로를 검사하고, [`candidates_check()`](../scripts/validate_t01_package.py#L52-L71)는 실제 PNG 목록과 매니페스트가 일대일로 맞는지 확인한다.

</details>

### 3. 검사·검수·최종 카드·서비스 결과를 어디서 확인하나요?

> 후보 18장의 파일 규격은 `reports/spec_check.json`, 이미지에서 확인한 요소와 점수는 `reviews/review_records.json`, 최종 판정은 `reports/review_summary.json`에 있습니다. 같은 후보 ID를 따라가면 왜 통과하거나 떨어졌는지 알 수 있습니다. 뽑힌 여섯 장은 `outputs/final/`에 있습니다.
>
> ImageGen으로 만든 사막 관측소는 v1·v2·v3와 v2 수정본까지 네 장입니다. `fixtures/service_candidates_manifest.json`에서 요청 문장과 원본 경로를 찾고, 같은 ID로 `reviews/service_review_records.json`에서 점수를 확인합니다. 최종 여섯 장은 Pillow로 만든 18장에서 골랐습니다.

**보여 줄 것** · [규격 검사](spec_check.json) · [이미지 검수](../reviews/review_records.json) · [최종 선택 6건](review_summary.json#L313-L320) · [최종 카드](../outputs/final/) · [서비스 원본](../fixtures/service_candidates/) · [서비스 요청 목록](../fixtures/service_candidates_manifest.json) · [서비스 검수](../reviews/service_review_records.json).

<details>
<summary>코드와 자세한 근거</summary>

| 보여 달라고 한 것 | 바로 열 링크 | 화면에서 짚을 값 |
| --- | --- | --- |
| 검사 결과 | [사막 관측소 v3 규격 한 행](spec_check.json#L125-L135) | `spec_pass: true`, `size: [1024, 1024]` |
| 이미지 검수 | [사막 관측소 v3 기록](../reviews/review_records.json#L784-L828) | `required_met`의 망원경·관측 돔, `forbidden_found: []` |
| 최종 선택 | [장면별 선택 6건](review_summary.json#L313-L320) · [최종 이미지 폴더](../outputs/final/) | `scene_04`의 값이 `scene_04__prompt_v3` |
| 실제 서비스 | [서비스 원본 네 장](../fixtures/service_candidates/) · [v3 요청 행](../fixtures/service_candidates_manifest.json#L30-L42) · [v3 검수 행](../reviews/service_review_records.json#L146-L189) | 같은 서비스 후보 ID와 입력 문장 |

- **모의 후보를 찾는 순서** · [규격 검사 18건](spec_check.json) → [검수 18건](../reviews/review_records.json) → [후보 판정과 장면별 선택](review_summary.json) → [최종 PNG 6장](../outputs/final/). 각 JSON의 `asset_id`를 검색하면 같은 이미지의 기록을 이어 볼 수 있다.
- **서비스 후보를 찾는 순서** · [서비스 매니페스트](../fixtures/service_candidates_manifest.json)에서 실제 입력 문장과 파일 경로를 확인한 뒤, [서비스 원본](../fixtures/service_candidates/)과 [서비스 검수 기록](../reviews/service_review_records.json)을 같은 ID로 찾는다. 서비스 후보는 비교 실험에 쓰고, 최종 6장은 모의 후보에서 선별한다.
- **코드 설명** · [`check_candidates()`](../scripts/check_t01_candidates.py#L26-L45)가 규격 보고서를 쓴다. [`run_review()`](../scripts/review_t01_candidates.py#L220-L247)가 선별 요약을 쓰고 [`copy_final()`](../scripts/review_t01_candidates.py#L205-L217)이 원본 후보 파일을 최종 폴더로 복사한다.

</details>

### 4. 점수 기준을 먼저 정했다는 증거와 재실행 안내는 어디에 있나요?

> 검수 기준을 먼저 기록했습니다. `e07ec31`에서 품질 보고서에 항목별 0·1·2점 기준을 넣었고, 이후 `a09ff57`에서 후보 PNG를 올렸습니다. 중간에 팔레트 계산법을 바꾼 이유도 보고서에 남아 있습니다. 보고서는 검수 기준, 버전 비교, 선택 근거, 실패 분석, AI 제안 검증 순서입니다.
>
> README에는 설치부터 생성·검사·검수·선별·검증까지 다시 실행할 명령이 있습니다. 서비스 절에는 2026년 12월 8일에 확인한 이용 한도와 약관이 있습니다. 이번 ImageGen 실험은 별도 구매 없이 진행했고, 사용 한도는 플랜에 따라 달라집니다.

**보여 줄 것** · [기준 커밋](https://github.com/hollith7-web/codyssey-a-n-01/commit/e07ec31) → [후보 커밋](https://github.com/hollith7-web/codyssey-a-n-01/commit/a09ff57) · [품질 보고서](QUALITY_REPORT.md) · [설치와 실행](../README.md#설치) · [서비스 확인일과 이용 조건](../README.md#L95).

<details>
<summary>코드와 자세한 근거</summary>

**추가 요청이 나오면** · 설치는 [README 설치](../README.md#설치), 실행 순서는 [README 명령](../README.md#후보-생성과-선별), 서비스 한도·약관 확인일은 [서비스 조건 문단](../README.md#L95)으로 바로 간다.

- **커밋 증거** · [초기 기준 `e07ec31`](https://github.com/hollith7-web/codyssey-a-n-01/commit/e07ec31) → [팔레트 기준과 렌더 수정 `a9f4445`](https://github.com/hollith7-web/codyssey-a-n-01/commit/a9f4445) → [생성·검사 구현과 후보 PNG `a09ff57`](https://github.com/hollith7-web/codyssey-a-n-01/commit/a09ff57). 커밋의 변경 파일을 보여 주면 기준과 결과물의 순서를 설명할 수 있다.
- **보고서와 실행 안내** · [검수 기준](QUALITY_REPORT.md#검수-기준), [버전 비교](QUALITY_REPORT.md#버전-비교), [선택 근거](QUALITY_REPORT.md#선택-근거), [실패 분석](QUALITY_REPORT.md#실패-분석), [AI 제안 검증](QUALITY_REPORT.md#ai-제안-검증)이 있다. [설치](../README.md#설치)와 [후보 생성·선별](../README.md#후보-생성과-선별)에 각 단계의 명령이 있다.
- **서비스 사용 조건** · [README의 서비스 비교](../README.md#실제-서비스-비교)는 2026-12-08에 확인한 플랜별 한도와 적용 약관을 안내하며, 이 실험은 내장 ImageGen에서 별도 API 키나 추가 구매 없이 실행했다고 기록한다.
- **코드 설명** · [`report_check()`](../scripts/validate_t01_package.py#L102-L124)는 품질 보고서의 필수 절과 서로 다른 원인의 실패 사례를 확인한다. 기준이 후보보다 먼저 커밋됐는지는 위 Git 기록으로 확인한다.

</details>

## 코드 구조 및 설계

### 5. 생성기·브리프 변수·검사·선별을 어디서 설명하고, AI 사용 범위는 어떻게 밝히나요?

> 과제에서 제공한 부분은 Pillow로 배경·도형·아이콘을 그리는 규칙과 생성기 뼈대입니다. 저는 프로젝트 구현 전반을 AI에 맡겼습니다. 완성된 저장소에는 여섯 장면을 세 버전씩 생성하는 반복문, 파일 검사, 검수 결과를 합쳐 장면당 한 장을 고르는 코드가 들어 있습니다.
>
> 예를 들어 브리프의 망원경은 서비스 문장에서는 ‘망원경’으로 들어가고, Pillow에는 `triangle`로 전달됩니다. 생성기가 그 결과를 PNG로 저장하면 검사기가 파일을 열어 규격을 확인합니다. 선별기는 같은 후보 ID로 검사 결과와 검수 기록을 합쳐 네 조건을 통과한 후보 중 최고점을 고릅니다.

**보여 줄 것** · [구현 커밋](https://github.com/hollith7-web/codyssey-a-n-01/commit/a09ff57) · [프롬프트에 값 넣는 줄](../scripts/t01.py#L87-L91) → [PNG 그리는 줄](../scripts/generate_t01_public_samples.py#L263-L270) → [규격 검사](../scripts/check_t01_candidates.py#L11-L23) → [최종 선택](../scripts/review_t01_candidates.py#L179-L185). 본인이 직접 맡은 부분을 물으면 직접 수행한 작업만 말합니다.

<details>
<summary>코드와 자세한 근거</summary>

| 질문 | 화면에 띄울 코드 | 한 문장으로 설명 |
| --- | --- | --- |
| “어디서 그려요?” | [`with render_candidate(...)`](../scripts/generate_t01_public_samples.py#L263-L270) | 사막 관측소의 색·아치·아이콘 목록과 버전 설정을 Pillow 렌더러에 넘겨 PNG를 저장한다. |
| “프롬프트에 브리프 값이 어떻게 들어가요?” | [`body.format_map(variables)`](../scripts/t01.py#L87-L91) | 템플릿의 `{theme}`에 ‘사막 관측소’, `{required_elements}`에 ‘망원경, 관측 돔’이 들어간다. |
| “뭘 검사해요?” | [`image.size, image.mode, image.format`](../scripts/check_t01_candidates.py#L11-L23) | 위치를 찾은 뒤 실제 파일을 열어 크기·색상 모드·포맷을 확인한다. |
| “어떻게 한 장을 골라요?” | [`all(row["checks"].values())`, `max(...)`](../scripts/review_t01_candidates.py#L179-L185) | 네 조건을 전부 통과한 장면 내 후보만 남긴 뒤 스타일 점수가 가장 높은 한 장을 고른다. |

| 평가자에게 열어 줄 코드 | 그 자리에서 설명할 동작 |
| --- | --- |
| [`read_prompt()`와 `prompt_variables()`](../scripts/t01.py#L79-L113) | `read_prompt()`가 자연어 본문과 `[render]` 설정을 나눈다. 브리프의 주제·색상·필수 및 금지 요소 같은 값은 `prompt_variables()`를 통해 자연어 템플릿에 넣을 수 있다. |
| [모의 생성 루프](../scripts/generate_t01_public_samples.py#L228-L283) · [`render_candidate()`](../scripts/generate_t01_public_samples.py#L176-L216) | 루프가 장면과 버전을 정해 대표색·중심 도형·아이콘·렌더 설정을 넘긴다. 렌더러가 배경과 도형을 그린 뒤 질감, 대비, 조명을 적용한다. |
| [`inspect_image()`](../scripts/check_t01_candidates.py#L11-L23) | 실제 파일을 열어 포맷·크기·색상 모드를 읽고, 실패 이유와 통과 여부를 반환한다. |
| [`score_reviews()`와 `decide()`](../scripts/review_t01_candidates.py#L136-L202) | 후보 ID로 규격 결과와 검수 기록을 모아 조건별 결과를 만든다. 네 조건을 통과한 후보 중 장면별 최고점 한 장을 고른다. |

[Git 변경 이력](../README.md#제작과-수정-이력)에는 기준 초안, 구현, 검수 반영, 최종 검증이 차례로 있다. 개인 기여를 물으면 직접 확인한 증거만 제시하고, 저장소에 기록된 검수의 출처는 `review_provenance`에서 읽는다.

</details>

### 6. 시드는 어디서 만들고, 왜 같은 후보를 다시 생성할 수 있나요?

> 시드는 그림을 그릴 때 쓰는 난수의 시작값입니다. 생성 루프에서 기본값에 장면 번호의 10배와 버전 번호를 더합니다. 사막 관측소 v3는 `4100 + 4 × 10 + 3 = 4143`이고, 이 값을 `random.Random(seed)`에 넘깁니다.
>
> 후보마다 난수 생성기를 새로 만들고 중심 도형 위치, 아이콘 자리, 질감 순으로 값을 뽑습니다. 같은 코드와 설정, 같은 실행 환경에서 같은 시드를 쓰면 이 순서와 값이 같아집니다. 실제로 두 폴더에 따로 생성한 PNG 18쌍이 바이트까지 일치했습니다. 버전을 바꾸면 시드도 달라져 아이콘 자리가 달라질 수 있습니다.

**보여 줄 것** · [시드 계산](../scripts/generate_t01_public_samples.py#L253) → [`random.Random(seed)` 호출](../scripts/generate_t01_public_samples.py#L263-L266) → [생성 기록의 4143](../fixtures/t01_candidates_manifest.json#L134-L145).

<details>
<summary>코드와 자세한 근거</summary>

**화면에서 짚기** · `4100 + 4 × 10 + 3 = 4143`이라고 말하고, 이 값이 난수 생성기의 시작점이라고 설명한다. 사본의 서로 다른 출력 폴더 두 곳에서 같은 명령으로 생성한 PNG 18쌍을 비교했고, 18쌍 모두 바이트가 일치했다.

- **코드에서 가리킬 줄** · [시드 공식과 난수 객체 생성](../scripts/generate_t01_public_samples.py#L249-L267)에서 `seed = ...`와 `random.Random(seed)`를 같이 보여 준다. [렌더러](../scripts/generate_t01_public_samples.py#L176-L216)는 시드가 적용된 난수를 중심 위치 이동, 아이콘 배치, 질감에 사용한다. [매니페스트](../fixtures/t01_candidates_manifest.json)의 `seed_or_request_id`에서 실제 값을 확인할 수 있다.
- **재현 범위** · [README 재현 조건](../README.md#후보-생성과-선별)에 동일 환경의 바이트 비교와 환경 차이가 있을 때의 픽셀 허용 범위가 있다. 버전별 시드가 다르므로 위치 차이에는 난수도 영향을 준다. ImageGen은 서비스에서 시드를 제공하지 않아 입력 문장과 저장된 원본을 근거로 비교한다.

</details>

### 7. 규격 검사에서 매니페스트의 예시 오류 필드를 읽나요?

> 아니요. 규격을 판정할 때는 매니페스트에서 `filename`으로 파일을 찾고, Pillow로 열어 형식·크기·색상 모드를 읽습니다. `expected_sample_issue`는 생성기가 넣어 둔 오류를 설명하는 메모입니다.
>
> 확인용 사본에서 안개 낀 항구 v1의 오류 설명을 지우고, 정상인 사막 관측소 v3에는 가짜 오류 설명을 넣었습니다. 검사 결과는 두 번 모두 17장 통과, 1장 탈락이었고 결과 JSON도 같았습니다. 실제 너비가 768픽셀인 항구 v1만 `size_mismatch`로 떨어졌습니다.

**보여 줄 것** · [파일 경로를 읽는 줄](../scripts/check_t01_candidates.py#L30-L33) → [크기 검사](../scripts/check_t01_candidates.py#L11-L23) → [768×1024 탈락 기록](spec_check.json#L35-L46).

<details>
<summary>코드와 자세한 근거</summary>

**화면에서 짚기** · 마지막 링크의 `size: [768, 1024]`와 `reasons: ["size_mismatch"]`를 같이 읽는다. 사본에서 이 후보의 오류 라벨을 `null`로 바꿨을 때도 두 값은 그대로였다.

- **코드에서 가리킬 줄** · [`check_candidates()`](../scripts/check_t01_candidates.py#L26-L42)는 `manifest[asset]["filename"]`으로 파일을 찾아 [`inspect_image()`](../scripts/check_t01_candidates.py#L11-L23)에 넘긴다. 그 함수는 이미지 파일의 `size`, `mode`, `format`만 읽는다. [생성기](../scripts/generate_t01_public_samples.py#L251-L278)는 오류 설명을 목록에 남기며, [패키지 검증기](../scripts/validate_t01_package.py#L52-L71)는 그 필드가 목록에 있는지 확인한다.
- **실행 증거** · 후보 사본에서 정상 파일 하나에 가짜 오류 설명을 넣고, 원래 크기 오류 후보에 있던 설명을 지운 뒤 규격 검사 명령을 다시 실행했다. 표준 출력과 규격 JSON이 처음과 일치했다. `scene_02__prompt_v1`은 계속 `size_mismatch`이고 결과는 17장 통과, 1장 탈락이었다. 발표에서 직접 재현하려면 사본의 PNG는 그대로 둔 채 매니페스트의 설명 필드만 바꾸고, `check_t01_candidates.py --root <사본 경로>`를 두 번 비교한다.

</details>

## 핵심 기술 원리 적용

### 8. 같은 장면의 모의 v1과 v3 점수는 어디서 어떻게 달라졌나요?

> 사막 관측소는 v1이 4점, v3가 7점입니다. 3점 차이 중 2점은 조명, 1점은 재질에서 났습니다. `light`가 `none`에서 `top_left`로 바뀌어 왼쪽 위에 부드러운 빛이 보입니다. `grain`도 `dots`에서 `paper`로 바뀌어 굵은 점 대신 고운 입자가 보입니다.
>
> 팔레트는 두 장 모두 기준에 맞는 픽셀이 80%를 넘어 2점입니다. 구도는 두 장 모두 1점입니다. v3에서도 삼각형과 원이 오른쪽에 몰려 있어 여백이 한쪽으로 치우쳤습니다.

**보여 줄 것** · [v1 PNG](../fixtures/t01_candidates/scene_04__prompt_v1.png)와 [v3 PNG](../fixtures/t01_candidates/scene_04__prompt_v3.png)를 나란히 띄우고 [v1 점수](../reviews/review_records.json#L638-L681), [v3 점수](../reviews/review_records.json#L784-L829)를 보여 줍니다.

<details>
<summary>코드와 자세한 근거</summary>

| v1 · 4점 | v3 · 7점 |
| --- | --- |
| <img src="../fixtures/t01_candidates/scene_04__prompt_v1.png" width="190" alt="사막 관측소 모의 v1"> | <img src="../fixtures/t01_candidates/scene_04__prompt_v3.png" width="190" alt="사막 관측소 모의 v3"> |
| 왼쪽 위에 뚜렷한 광원이 없고 비교적 굵은 점이 보인다. | 왼쪽 위 밝은 부분과 고운 입자를 짚는다. 오른쪽에 모인 두 아이콘은 구도가 여전히 1점인 이유다. |

| 스타일 항목 | v1 | v3 | 비교할 근거 |
| --- | ---: | ---: | --- |
| 팔레트 | 2 | 2 | 유사 픽셀 비율 약 97.02%와 98.15%로 둘 다 2점 구간이다. |
| 조명 | 0 | 2 | v1에서는 왼쪽 위 광원이 약하고 v3에서는 부드러운 빛과 아이콘 윤곽이 보인다. |
| 구도 밀도 | 1 | 1 | v3에서도 두 아이콘이 오른쪽에 모여 있다. |
| 재질 | 1 | 2 | v1의 비교적 굵은 점과 v3의 고운 종이 입자를 비교한다. |

- **보여 줄 자료** · [모의 v1 PNG](../fixtures/t01_candidates/scene_04__prompt_v1.png), [모의 v3 PNG](../fixtures/t01_candidates/scene_04__prompt_v3.png), [v1 설정](../prompts/v1.txt), [v3 설정](../prompts/v3.txt), [후보별 검수](../reviews/review_records.json). 검수 파일에서 `scene_04__prompt_v1`과 `scene_04__prompt_v3`을 찾아 `style_scores`, `style_metrics`, `style_rationale`을 비교한다.
- **코드 설명** · [`draw_noise()`, `apply_contrast()`, `apply_light()`](../scripts/generate_t01_public_samples.py#L108-L143)는 점·종이 효과와 대비·광원을 적용한다. [렌더러의 적용 순서](../scripts/generate_t01_public_samples.py#L197-L216)도 함께 가리킨다.

</details>

### 9. 최종 카드 한 장을 어떤 판정 근거로 골랐나요?

> 사막 관측소에서는 v3만 네 조건을 모두 통과했습니다. 1024×1024 RGB PNG이고, 망원경 삼각형과 돔 원이 둘 다 보입니다. 실제 로고와 워터마크도 없습니다. 색상 2점, 조명 2점, 구도 1점, 재질 2점으로 총 7점이라 합격선 6점을 넘었습니다.
>
> 같은 장면에서 v1과 v2는 모두 4점입니다. 특히 v2는 규격과 내용은 통과했지만 점수가 부족했습니다. 그래서 선별 요약에서 v3에만 `select`가 붙고 그 PNG가 최종 폴더에 복사됐습니다.

**보여 줄 것** · [v1·v2·v3 판정 비교](review_summary.json#L157-L209)의 v3 기록에서 `checks` 네 개가 모두 `true`이고 `decision`이 `select`인지 보여 줍니다. 그다음 [최종 카드](../outputs/final/scene_04__prompt_v3.png)를 엽니다.

<details>
<summary>코드와 자세한 근거</summary>

**코드로 한 번 더 답하기** · [조건식](../scripts/review_t01_candidates.py#L159-L164)에서 v3의 기록을 대입하면 `True`, `2 == 2`, `not []`, `7 >= 6`이 모두 참이다. [장면별 최종 선택](review_summary.json#L313-L320)의 `scene_04`와 [실제 최종 PNG](../outputs/final/scene_04__prompt_v3.png)로 마무리한다.

- **보여 줄 자료** · [선별 요약](review_summary.json)에서 `scene_04__prompt_v3`의 `checks` 네 값, `style_score`, `decision`을 보여 준다. 각각 모두 참, 7점, `select`다. `selected_by_scene.scene_04`도 같은 ID이며, 결과는 [최종 PNG](../outputs/final/scene_04__prompt_v3.png)에 있다.
- **코드 설명** · [조건을 계산하는 부분](../scripts/review_t01_candidates.py#L153-L174)은 파일, 필수 요소, 금지 요소, 스타일 합격선을 각각 확인한다. [`decide()`](../scripts/review_t01_candidates.py#L179-L202)는 네 조건을 모두 통과한 후보끼리 비교하고, 동점이면 최신 버전을 우선한다. 장면 전체에 합격 후보가 없으면 재생성 대상으로 기록한다.

</details>

### 10. 실패 후보 한 건을 ID로 끝까지 추적할 수 있나요?

> 사막 관측소 v1이 두 가지 이유로 탈락했습니다. **하단에 `SAMPLE` 워터마크가 있었고, 스타일이 4점으로 합격선 6점에 못 미쳤습니다.** 후보 ID는 `scene_04__prompt_v1`입니다.
>
> 생성 목록에서 이 ID의 파일을 열면 아래쪽 글자가 보입니다. 같은 ID의 규격 기록은 1024×1024 PNG라서 통과입니다. 워터마크는 그림을 보고 적은 검수 기록에 나옵니다. 선별 결과에는 금지 요소와 스타일 두 조건이 모두 실패로 표시돼 있습니다. 이 원본은 실패 사례로 보관했고, 워터마크가 없고 7점인 `scene_04__prompt_v3`를 최종 카드로 골랐습니다.

**보여 줄 것**

1. [후보 목록](../fixtures/t01_candidates_manifest.json#L110-L121)에서 `scene_04__prompt_v1`을 가리킵니다.
2. [실제 이미지](../fixtures/t01_candidates/scene_04__prompt_v1.png) 아래쪽의 **`SAMPLE`**을 보여 줍니다.
3. [규격 결과](spec_check.json#L103-L113)는 통과, [이미지 검수](../reviews/review_records.json#L638-L668)는 워터마크 발견이라고 짚습니다.
4. [탈락 판정](review_summary.json#L157-L175)에서 `reject`를, [최종 선택](review_summary.json#L313-L320)에서 `scene_04__prompt_v3`를 보여 줍니다.

<details>
<summary>코드와 자세한 근거</summary>

[선별 코드](../scripts/review_t01_candidates.py#L153-L202)는 규격과 금지 요소를 따로 검사한다. 규격 결과는 `true`지만 이미지 검수의 `forbidden_found`에 워터마크가 들어 있으므로, `not forbidden_found`는 `false`다. 이 후보는 스타일도 4점이라 6점 합격선에 못 미친다. [실패 분석의 조치](QUALITY_REPORT.md#L87-L94)에서 v1 제외와 같은 장면의 v3 선택을 확인할 수 있다.

</details>

## 심층 인터뷰

### 11. 수정한 AI 제안 하나와, 수정 결과를 확인한 검사는 무엇인가요?

> 수정한 건 **AI가 제안한 색상 검사 기준**입니다. 처음에는 픽셀이 지정한 두 색 중 하나와 비슷해야 통과했습니다. 그런데 배경을 그릴 때 두 색을 섞으니까, 의도한 중간색도 검사에서 빠졌습니다. 그래서 두 색 사이의 혼합색까지 비교 대상에 넣었습니다.
>
> 같은 사막 관측소 v3에 두 계산법을 적용하면 기준에 든 픽셀 비율이 **46.17%에서 98.15%로** 바뀝니다. 바뀐 기준으로 팔레트는 2점입니다. 마지막으로 `validate_t01_package.py`가 후보 18장의 픽셀을 다시 읽고 점수와 비율을 검수 기록과 대조했습니다. 검증 로그에 ‘규격과 팔레트 실측 일치’로 통과했습니다.

**보여 줄 것** · [AI 제안 검증](QUALITY_REPORT.md#ai-제안-검증) · [기준 변경 이력](QUALITY_REPORT.md#기준-변경-이력) → [수정한 색상 계산](../scripts/review_t01_candidates.py#L21-L39) → [재계산 코드](../scripts/validate_t01_package.py#L66-L70) → [검증 로그의 ‘규격과 팔레트 실측 일치’](validation.txt#L3).

<details>
<summary>코드와 자세한 근거</summary>

**같은 이미지에 두 기준을 적용한 결과** · [사막 관측소 v3 원본](../fixtures/t01_candidates/scene_04__prompt_v3.png)의 1,048,576픽셀에 [보고서의 변경 전후 기준](QUALITY_REPORT.md#L42)을 각각 적용했다. 두 방식 모두 RGB 거리 한도는 58이다.

| 비교 대상 | 기준 안에 든 픽셀 | 비율 |
| --- | ---: | ---: |
| 지정한 두 색 중 가까운 색 | 484,101개 | 46.17% |
| 두 색과 그 사이의 혼합색 중 가까운 색 | 1,029,158개 | 98.15% |

이 표는 현재 PNG로 두 공식을 비교한 결과다. 패키지 검증기는 현재 공식의 측정값이 저장된 값과 일치하는지 검사한다.

**쉽게 그려서 설명하기** · 종이에 ‘어두운 색 — 중간색 — 밝은 색’을 그린다. 기존 방식은 양 끝과 비교해서 가운데도 멀다고 셌고, 지금은 선 위에서 픽셀에 가장 가까운 색을 찾는다. 코드에서는 `projection`이 선 위의 위치, `distance_squared`가 그 위치까지 거리의 제곱이다.

- **수정 원리** · [배경 그리기](../scripts/generate_t01_public_samples.py#L35-L43)는 행별로 대표색을 섞는다. [`palette_score()`](../scripts/review_t01_candidates.py#L21-L39)는 픽셀을 두 대표색 사이의 선분에 투영하고, RGB 거리 58 이내의 픽셀을 센다. 가까운 픽셀 비율이 80% 이상이면 2점, 60% 이상 80% 미만이면 1점, 60% 미만이면 0점이다.
- **확인할 출력** · [후보 검증 코드](../scripts/validate_t01_package.py#L52-L71)는 색 비율과 점수를 18장 모두 재계산한다. [검증 로그](validation.txt)에서 후보 18장의 규격·팔레트 실측 일치와 최종 6장 평균 7.50을 찾는다. [AI 제안 검증](QUALITY_REPORT.md#ai-제안-검증)에는 변경 이유와 기록을 일부러 바꾼 사본에서 검증이 실패한 사례도 있다. 구두 답변에서는 저장소 기록과 자신이 직접 재실행한 범위를 구분해서 말한다.

</details>

### 12. 합격선을 바꿔 검수·선별만 다시 실행하면 무엇이 달라지나요?

> 기존 이미지와 검수 기록을 그대로 두고 `review_t01_candidates.py`에서 `--style-min`만 6과 7로 바꿔 판정했습니다. 두 번 모두 조건을 통과한 후보는 6장이고, 장면별 최종 선택도 같은 v3 여섯 장입니다.
>
> 합격선을 올릴 때 빠질 수 있는 건 정확히 6점인 후보입니다. 여기서는 v1·v2가 최고 5점이고 v3는 세 장이 7점, 세 장이 8점이라 6점 후보가 없습니다. 8점으로 올리면 앞 세 장면만 남고 뒤 세 장면은 다시 만들어야 합니다.

**보여 줄 것** · [6점에서 뽑힌 6장](review_summary.json#L313-L320)과 [7점에서 뽑힌 6장](review_summary_style7.json#L313-L320)을 나란히 엽니다. 평가자가 7점을 지정하면 아래 명령으로 선별만 다시 실행합니다.

```powershell
python -X utf8 scripts/review_t01_candidates.py --style-min 7 --output reports/review_summary_style7.json --final-dir outputs/final_style7
```

<details>
<summary>코드와 자세한 근거</summary>

[6점 판정](review_summary.json#L193-L209)과 [7점 판정](review_summary_style7.json#L193-L209)에서 사막 관측소 v3의 네 조건이 모두 참인지 비교한다.

**“그럼 8점이면?”이라고 물으면** · 실제 코드로 다시 계산했을 때 8점을 받은 `scene_01`~`scene_03`만 선택됐다. 7점인 `scene_04`~`scene_06`은 장면 내 합격 후보가 없어 `regenerate`가 됐다. [합격선 비교와 선택 규칙](../scripts/review_t01_candidates.py#L153-L202)

저장소 루트에서 기존 후보와 검수 기록을 두고 다음 명령을 실행한다. 평가자가 다른 점수를 지정하면 `--style-min` 값과 별도 출력 경로를 함께 바꾼다. Windows에서 `python` 대신 `py`를 쓰는 환경이라면 명령의 첫 단어만 바꾼다.

```powershell
python -X utf8 scripts/review_t01_candidates.py --style-min 6
python -X utf8 scripts/review_t01_candidates.py --style-min 7 --output reports/review_summary_style7.json --final-dir outputs/final_style7
```

- **비교할 곳** · [6점 요약](review_summary.json)과 [7점 요약](review_summary_style7.json)에서 `style_min`, 후보별 `checks`와 `decision`, `selected_by_scene`을 나란히 본다. 합격선 필드와 사유 문구에는 각 실행의 숫자가 들어가며 판정과 최종 ID는 일치한다.
- **코드 설명** · [CLI 옵션](../scripts/review_t01_candidates.py#L250-L268)이 임계값과 출력 위치를 받는다. [후보 합격 조건](../scripts/review_t01_candidates.py#L153-L165)의 `score >= style_min`이 해당 점수를 사용한다. [최종 패키지 검증](../scripts/validate_t01_package.py#L74-L99)은 최종 평균을 별도로 검사한다.

</details>

### 13. 코드가 매긴 점수와 사람이 판단한 점수는 어떻게 구분하나요?

> 검수 기록의 `mode.style`을 보면 팔레트는 `auto`, 조명·구도·재질은 `human`입니다. 사막 관측소 v3에서 코드는 지정한 색 범위에 드는 픽셀을 약 98.15%로 계산했습니다. 80% 이상이면 2점이라 팔레트가 2점입니다.
>
> 조명은 왼쪽 위에서 빛이 들어오면서 삼각형과 원의 테두리도 보여서 2점입니다. 구도는 두 기호가 오른쪽에 몰려 1점입니다. 사람이 따로 매긴 팔레트 2점은 코드와 비교하려고 기록한 값이고, 총점에는 자동 팔레트 점수를 한 번만 더합니다.

**보여 줄 것** · [v3 검수 한 행](../reviews/review_records.json#L784-L829)에서 `palette: auto`와 `lighting: human`을 먼저 짚고, 팔레트 비율과 조명 근거를 각각 보여 줍니다.

<details>
<summary>코드와 자세한 근거</summary>

**화면에서 짚기** · `mode.style.palette: "auto"`와 `style_metrics.palette: 0.9814815521240234`를 읽는다. 이 값은 1,048,576개 픽셀 중 1,029,158개가 색상 기준 안에 들어왔다는 뜻이다. 이어서 `lighting: "human"`과 조명 근거를 보여 주며, 사진에서 왼쪽 위 밝은 부분과 또렷한 아이콘 테두리를 짚는다.

- **기록에서 가리킬 필드** · [후보 검수 기록](../reviews/review_records.json)의 `scene_04__prompt_v3`에서 `mode.style.palette`은 `auto`, `lighting`, `density`, `texture`는 `human`이다. `style_metrics.palette`는 계산한 비율, `style_scores.palette`는 그 비율을 점수화한 값, `human_style_scores.palette`는 별도로 기록한 사람의 팔레트 점수다. `style_rationale`에는 이미지의 어느 부분을 관찰했는지가 있다.
- **코드 설명** · [`prepare_reviews()`](../scripts/review_t01_candidates.py#L42-L72)는 자동 팔레트 점수와 비율을 채우고 사람 검수용 필드를 준비한다. 같은 후보 ID라도 PNG가 바뀌었는지는 파일 해시로 구분한다. [`review_is_complete()`](../scripts/review_t01_candidates.py#L84-L117)는 점수 범위와 필요한 지표·관찰 근거가 입력됐는지 확인한다.

</details>

### 14. 실제 ImageGen v1과 v3는 어떻게 달랐고, 프롬프트를 어디서 더 고치겠나요?

> ImageGen으로 만든 사막 관측소는 v1이 5점, v3가 8점입니다. 둘 다 망원경과 돔이 있고 금지 요소도 없었습니다. v1은 하단 제목과 보조 그림에 시선이 나뉘었습니다. v3에는 두 사물의 윤곽을 강조하고 왼쪽 위 빛과 고운 입자를 넣으라고 적었습니다. 결과에서 두 사물이 좌우로 분리됐고, 하늘과 모래의 질감이 보였습니다.
>
> v1을 다시 요청한다면 ‘제목과 보조 패널을 빼고, 망원경과 돔을 한 장면에 좌우로 배치해 주세요’라고 쓰겠습니다. 실제로 다시 생성해 본 건 v2입니다. 왼쪽 위의 호박색 빛과 하늘·사구의 고운 종이 입자를 지정했을 때 4점에서 8점이 됐습니다.

**보여 줄 것** · [v1 요청](../fixtures/service_candidates_manifest.json#L12) · [v3 요청](../fixtures/service_candidates_manifest.json#L40) · [v1 검수](../reviews/service_review_records.json#L3-L52) · [v3 검수](../reviews/service_review_records.json#L147-L196) · [서비스 v1 원본](../fixtures/service_candidates/scene_04__prompt_v1__service.png) · [서비스 v3 원본](../fixtures/service_candidates/scene_04__prompt_v3__service.png) · [v2를 다시 만들 때 추가한 문장](../fixtures/service_candidates_manifest.json#L54) · [세 결과의 점수 비교](QUALITY_REPORT.md#실제-이미지-생성-서비스-비교).

<details>
<summary>코드와 자세한 근거</summary>

| 서비스 v1 · 5점 | 서비스 v3 · 8점 |
| --- | --- |
| <img src="../fixtures/service_candidates/scene_04__prompt_v1__service.png" width="190" alt="ImageGen 사막 관측소 v1"> | <img src="../fixtures/service_candidates/scene_04__prompt_v3__service.png" width="190" alt="ImageGen 사막 관측소 v3"> |
| [v1 점수 근거](../reviews/service_review_records.json#L3-L52)에서 하단 제목·보조 패널을 짚는다. | [v3 점수 근거](../reviews/service_review_records.json#L147-L196)에서 왼쪽 위 빛, 사구 입자, 좌우로 떨어진 망원경과 돔을 짚는다. |

| 서비스 후보 | 저장된 관찰 | 스타일 점수 |
| --- | --- | ---: |
| [v1](../fixtures/service_candidates/scene_04__prompt_v1__service.png) | 하단 제목과 보조 패널이 시선을 나눔. 밝은 지평선은 있지만 왼쪽 위 광원이 분명하지 않음. | 5/8 |
| [v3](../fixtures/service_candidates/scene_04__prompt_v3__service.png) | 왼쪽 위의 빛, 하늘과 사구의 잔입자, 두 주요 사물의 간격과 윤곽이 보임. | 8/8 |
| [v2 재생성](../fixtures/service_candidates/scene_04__prompt_v2__service_r2.png) | 왼쪽 위의 부드러운 호박색 빛과 하늘·사구의 미세한 종이 입자를 지정한 뒤, 원래 v2의 4점에서 8점으로 바뀜. | 8/8 |

- **문구와 근거** · [실제 요청 문장](../fixtures/service_candidates_manifest.json)의 `prompt_text`에서 v1과 v3의 대비, 조명, 재질 지시를 비교한다. [서비스 검수](../reviews/service_review_records.json)의 `required_met`, `forbidden_found`, `style_rationale`을 원본과 함께 보여 준다. 두 버전 모두 필수 요소가 기록됐고 금지 요소 목록은 비어 있어, 기록상 차이는 주로 스타일에서 나타났다. [서비스 버전 비교](QUALITY_REPORT.md#실제-이미지-생성-서비스-비교)
- **코드와 실험 범위** · [`read_prompt()`](../scripts/t01.py#L79-L100)는 서비스에 보낸 자연어 본문과 Pillow 렌더 지시를 구분한다. [README의 서비스 절차](../README.md#실제-서비스-비교)는 `[render]` 위의 문장을 전송한 방식을 설명한다. 서비스에서 시드를 제공하지 않았으므로, 각 결과는 저장된 입력과 PNG를 근거로 설명한다.

</details>
