# A-N-01 동료평가 문항별 가이드

코디세이 A-N-01 동료평가의 14개 문항을 순서대로 정리했다. **답변**은 바로 말하고, **보여 줄 것**은 화면에 띄우면 된다. 코드나 숫자의 근거를 더 물으면 **코드와 자세한 근거**를 펼친다. 구현에 AI를 사용했고, 직접 한 작업은 실제 경험대로 설명한다.

**프로젝트 한 문장** · 장면 브리프와 버전별 설정으로 Pillow 후보 18장을 만들고, 자동 검사와 이미지 검수 기록을 합쳐 장면마다 최종 카드 한 장씩을 고른다.

## 기능 동작 검증

### 1. 장면 브리프 6건과 프롬프트 세 버전은 어디에 있나요?

**답변** · “프롬프트는 저장소의 `prompts/` 폴더에 `v1.txt`, `v2.txt`, `v3.txt`로 있습니다. 장면 6개의 브리프는 `fixtures/t01_briefs.json`에 있습니다.”

**보여 줄 것** · [v1 설정](../prompts/v1.txt#L3-L7) · [v2 설정](../prompts/v2.txt#L3-L7) · [v3 설정](../prompts/v3.txt#L3-L8) · [장면 브리프](../fixtures/t01_briefs.json) · [버전별 변경표](../prompts/CHANGES.md#L3-L9).

<details>
<summary>코드와 자세한 근거</summary>

**추가로 열어 볼 곳** · [`prompts/v1.txt`](../prompts/v1.txt#L3-L7) → [`prompts/v2.txt`](../prompts/v2.txt#L3-L7) → [`prompts/v3.txt`](../prompts/v3.txt#L3-L8). 링크를 열고 `[render]` 아래 줄을 보여 준다.

| 화면에서 짚을 값 | [v1](../prompts/v1.txt#L3-L7) | [v2](../prompts/v2.txt#L3-L7) | [v3](../prompts/v3.txt#L3-L8) |
| --- | --- | --- | --- |
| 대비와 외곽선 | `contrast=1.0`, `outline_px=0` | `contrast=1.16`, `outline_px=4` | v2와 동일 |
| 조명과 질감 | `light=none`, `grain=dots` | v1과 동일 | `light=top_left`, `grain=paper`, `noise_count=14000` |

[사막 관측소 브리프](../fixtures/t01_briefs.json#L60-L75)를 열면 `#492D3B`·`#FAC58C`, 중심 아치, 망원경 삼각형과 돔 원이 한 화면에 나온다. 세 버전에서 바뀐 이유는 [변경표](../prompts/CHANGES.md#L3-L9)의 해당 행을 보여 준다.

- **화면에서 보여 줄 것** · [브리프](../fixtures/t01_briefs.json)에서 `scene_04`를 찾는다. `purpose`는 장면의 목적과 그리기 설정을 묶고, `required_elements`의 망원경·관측 돔은 각각 삼각형·원으로 그려진다. [v1](../prompts/v1.txt), [v2](../prompts/v2.txt), [v3](../prompts/v3.txt)의 `[render]` 아래와 [변경 이력](../prompts/CHANGES.md)을 비교한다.
- **코드 설명** · [`briefs_check()`](../scripts/validate_t01_package.py#L22-L39)는 장면마다 `scene_id`, `purpose`, `required_elements`, `forbidden_elements`, `style_rules`가 있는지 확인한다. [`prompts_check()`](../scripts/validate_t01_package.py#L42-L49)의 두 반복문은 세 버전과 여섯 장면을 조합해 템플릿을 18번 확인한다. [파서의 변수 검증](../scripts/t01.py#L87-L91)은 브리프에 없는 변수를 거부한다. v3 사본에서 `{theme}`을 `{weather}`로 바꿔 실행했을 때 오류가 나는 것도 확인했다.

</details>

### 2. 후보 PNG 18장과 매니페스트 18건은 어떻게 대응하나요?

**답변** · “장면 6개를 세 번씩 그려서 PNG가 18장입니다. 생성 목록에도 18줄의 기록이 있고, 후보 ID와 `.png` 파일 이름이 서로 맞습니다.”

**보여 줄 것** · [사막 관측소 v3의 생성 기록](../fixtures/t01_candidates_manifest.json#L134-L145)에서 `asset_id`와 `filename`을 읽고 [같은 이름의 PNG](../fixtures/t01_candidates/scene_04__prompt_v3.png)를 엽니다. 전체 수량은 [검증 로그 3번째 줄](validation.txt#L3)에서 확인합니다.

<details>
<summary>코드와 자세한 근거</summary>

**추가로 열어 볼 곳** · [매니페스트의 사막 관측소 v3 한 행](../fixtures/t01_candidates_manifest.json#L134-L145) → [그 행이 가리키는 PNG](../fixtures/t01_candidates/scene_04__prompt_v3.png).

**화면에서 짚기** · `asset_id`는 `scene_04__prompt_v3`, `filename`은 끝에 `.png`가 붙은 경로, `seed_or_request_id`는 `4143`이다. 아래쪽의 `source`는 `public_procedural_rule`, `license`는 `CC0-1.0`, `expected_sample_issue`는 `null`이다. 전체 18건이 일대일인 증거는 [검증 출력의 3번째 줄](validation.txt#L3)에서 보여 준다.

- **화면에서 보여 줄 것** · [후보 폴더](../fixtures/t01_candidates/)에서 [사막 관측소 v3 PNG](../fixtures/t01_candidates/scene_04__prompt_v3.png)를 열고, [매니페스트](../fixtures/t01_candidates_manifest.json)에서 같은 ID를 찾는다. 이 행에 장면, 버전, 상대 파일 경로, 모델, 시드 또는 요청 ID, 생성 시각, 출처, 라이선스, 예시 오류가 기록된다. 사막 관측소 v3의 시드는 `4143`이고 예시 오류는 `null`이다.
- **코드 설명** · [`ASSETS`와 경로 상수](../scripts/t01.py#L8-L23)가 후보 ID 형식을 정한다. [생성기의 파일·목록 저장부](../scripts/generate_t01_public_samples.py#L263-L283)가 PNG와 메타데이터를 함께 남긴다. [`load_manifest()`](../scripts/t01.py#L68-L76)는 후보 ID에 맞는 장면·버전·파일 경로를 검사하고, [`candidates_check()`](../scripts/validate_t01_package.py#L52-L71)는 실제 PNG 목록과 매니페스트가 일대일로 맞는지 확인한다.

</details>

### 3. 검사·검수·최종 카드·서비스 결과를 어디서 확인하나요?

**답변** · “모의 후보 18장의 규격 검사, 이미지 검수, 최종 판정은 각각 JSON에 있습니다. 최종 카드는 6장입니다. 실제 서비스에서는 사막 관측소 후보를 4장 만들고 따로 기록했습니다.”

**보여 줄 것** · [규격 검사](spec_check.json) · [이미지 검수](../reviews/review_records.json) · [최종 선택 6건](review_summary.json#L313-L320) · [최종 카드](../outputs/final/) · [서비스 원본](../fixtures/service_candidates/)과 [서비스 검수](../reviews/service_review_records.json).

<details>
<summary>코드와 자세한 근거</summary>

**추가로 열어 볼 곳** · 평가자가 물어본 파일만 아래 표에서 바로 연다.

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

**답변** · “검수 기준은 `e07ec31`에서 먼저 기록했고, 후보 PNG는 이후 `a09ff57`에서 올렸습니다. 설치부터 재실행까지의 명령과 서비스 한도·약관 확인 기록은 README에 있습니다.”

**보여 줄 것** · [기준 커밋](https://github.com/hollith7-web/codyssey-a-n-01/commit/e07ec31) → [후보 커밋](https://github.com/hollith7-web/codyssey-a-n-01/commit/a09ff57) · [품질 보고서](QUALITY_REPORT.md) · [설치와 실행](../README.md#설치) · [서비스 확인일과 이용 조건](../README.md#L95).

<details>
<summary>코드와 자세한 근거</summary>

**추가로 열어 볼 곳** · [기준을 넣은 커밋 `e07ec31`](https://github.com/hollith7-web/codyssey-a-n-01/commit/e07ec31) → [PNG를 넣은 커밋 `a09ff57`](https://github.com/hollith7-web/codyssey-a-n-01/commit/a09ff57). 첫 화면에서 `reports/QUALITY_REPORT.md`, 둘째 화면에서 `fixtures/t01_candidates/` 아래 PNG를 가리킨다.

**추가 요청이 나오면** · 설치는 [README 설치](../README.md#설치), 실행 순서는 [README 명령](../README.md#후보-생성과-선별), 서비스 한도·약관 확인일은 [서비스 조건 문단](../README.md#L95)으로 바로 간다.

- **커밋 증거** · [초기 기준 `e07ec31`](https://github.com/hollith7-web/codyssey-a-n-01/commit/e07ec31) → [팔레트 기준과 렌더 수정 `a9f4445`](https://github.com/hollith7-web/codyssey-a-n-01/commit/a9f4445) → [생성·검사 구현과 후보 PNG `a09ff57`](https://github.com/hollith7-web/codyssey-a-n-01/commit/a09ff57). 커밋의 변경 파일을 보여 주면 기준과 결과물의 순서를 설명할 수 있다.
- **보고서와 실행 안내** · [검수 기준](QUALITY_REPORT.md#검수-기준), [버전 비교](QUALITY_REPORT.md#버전-비교), [선택 근거](QUALITY_REPORT.md#선택-근거), [실패 분석](QUALITY_REPORT.md#실패-분석), [AI 제안 검증](QUALITY_REPORT.md#ai-제안-검증)이 있다. [설치](../README.md#설치)와 [후보 생성·선별](../README.md#후보-생성과-선별)에 각 단계의 명령이 있다.
- **서비스 사용 조건** · [README의 서비스 비교](../README.md#실제-서비스-비교)는 2026-12-08에 확인한 플랜별 한도와 적용 약관을 안내하며, 이 실험은 내장 ImageGen에서 별도 API 키나 추가 구매 없이 실행했다고 기록한다.
- **코드 설명** · [`report_check()`](../scripts/validate_t01_package.py#L102-L124)는 품질 보고서의 필수 절과 서로 다른 원인의 실패 사례를 확인한다. 기준이 후보보다 먼저 커밋됐는지는 위 Git 기록으로 확인한다.

</details>

## 코드 구조 및 설계

### 5. 생성기·브리프 변수·검사·선별을 어디서 설명하고, AI 사용 범위는 어떻게 밝히나요?

**답변** · “과제에서 제공한 생성기 뼈대와 공개 생성 규칙을 바탕으로 AI로 구현했습니다. 브리프를 템플릿과 렌더 설정에 넣고, Pillow로 카드를 그린 뒤, 검사와 검수 결과를 합쳐 한 장씩 고릅니다.”

**보여 줄 것** · [프롬프트에 값 넣는 줄](../scripts/t01.py#L87-L91) → [PNG 그리는 줄](../scripts/generate_t01_public_samples.py#L263-L270) → [규격 검사](../scripts/check_t01_candidates.py#L11-L23) → [최종 선택](../scripts/review_t01_candidates.py#L179-L185). 본인이 직접 맡은 부분을 물으면 직접 수행한 작업만 말합니다.

<details>
<summary>코드와 자세한 근거</summary>

**추가로 열어 볼 곳** · 평가자가 골라 준 기능의 진입점만 연다. 전체 스크립트에서 검색할 필요 없이 아래 줄을 짚으면 된다.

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

**답변** · “사막 관측소 v3의 시드는 `4100 + 4 × 10 + 3 = 4143`입니다. 같은 설정과 환경에서 이 값으로 난수를 시작하면 그림에 쓰는 위치와 질감 값도 같아집니다. 실제로 두 번 생성한 PNG 18쌍이 모두 일치했습니다.”

**보여 줄 것** · [시드 계산](../scripts/generate_t01_public_samples.py#L253) → [`random.Random(seed)` 호출](../scripts/generate_t01_public_samples.py#L263-L266) → [생성 기록의 4143](../fixtures/t01_candidates_manifest.json#L134-L145).

<details>
<summary>코드와 자세한 근거</summary>

**추가로 열어 볼 곳** · [시드 공식 한 줄](../scripts/generate_t01_public_samples.py#L253) → [그 값을 사용하는 `random.Random(seed)`](../scripts/generate_t01_public_samples.py#L263-L266) → [생성 기록의 `4143`](../fixtures/t01_candidates_manifest.json#L134-L145).

**화면에서 짚기** · `4100 + 4 × 10 + 3 = 4143`이라고 말하고, 이 값이 난수 생성기의 시작점이라고 설명한다. 사본의 서로 다른 출력 폴더 두 곳에서 같은 명령으로 생성한 PNG 18쌍을 비교했고, 18쌍 모두 바이트가 일치했다.

- **코드에서 가리킬 줄** · [시드 공식과 난수 객체 생성](../scripts/generate_t01_public_samples.py#L249-L267)에서 `seed = ...`와 `random.Random(seed)`를 같이 보여 준다. [렌더러](../scripts/generate_t01_public_samples.py#L176-L216)는 시드가 적용된 난수를 중심 위치 이동, 아이콘 배치, 질감에 사용한다. [매니페스트](../fixtures/t01_candidates_manifest.json)의 `seed_or_request_id`에서 실제 값을 확인할 수 있다.
- **재현 범위** · [README 재현 조건](../README.md#후보-생성과-선별)에 동일 환경의 바이트 비교와 환경 차이가 있을 때의 픽셀 허용 범위가 있다. 버전별 시드가 다르므로 위치 차이에는 난수도 영향을 준다. ImageGen은 서비스에서 시드를 제공하지 않아 입력 문장과 저장된 원본을 근거로 비교한다.

</details>

### 7. 규격 검사에서 매니페스트의 예시 오류 필드를 읽나요?

**답변** · “아니요. 검사기는 매니페스트에서 파일 경로를 가져와 PNG를 직접 엽니다. 오류 설명을 지워도 안개 낀 항구 v1의 실제 크기는 768×1024라서 그대로 탈락했습니다.”

**보여 줄 것** · [파일 경로를 읽는 줄](../scripts/check_t01_candidates.py#L30-L33) → [크기 검사](../scripts/check_t01_candidates.py#L11-L23) → [768×1024 탈락 기록](spec_check.json#L35-L46).

<details>
<summary>코드와 자세한 근거</summary>

**추가로 열어 볼 곳** · [파일 경로를 읽는 두 줄](../scripts/check_t01_candidates.py#L30-L33) → [크기와 실패 이유를 결정하는 줄](../scripts/check_t01_candidates.py#L11-L23) → [실제 규격 탈락 행](spec_check.json#L35-L46).

**화면에서 짚기** · 마지막 링크의 `size: [768, 1024]`와 `reasons: ["size_mismatch"]`를 같이 읽는다. 사본에서 이 후보의 오류 라벨을 `null`로 바꿨을 때도 두 값은 그대로였다.

- **코드에서 가리킬 줄** · [`check_candidates()`](../scripts/check_t01_candidates.py#L26-L42)는 `manifest[asset]["filename"]`으로 파일을 찾아 [`inspect_image()`](../scripts/check_t01_candidates.py#L11-L23)에 넘긴다. 그 함수는 이미지 파일의 `size`, `mode`, `format`만 읽는다. [생성기](../scripts/generate_t01_public_samples.py#L251-L278)는 오류 설명을 목록에 남기며, [패키지 검증기](../scripts/validate_t01_package.py#L52-L71)는 그 필드가 목록에 있는지 확인한다.
- **실행 증거** · 후보 사본에서 정상 파일 하나에 가짜 오류 설명을 넣고, 원래 크기 오류 후보에 있던 설명을 지운 뒤 규격 검사 명령을 다시 실행했다. 표준 출력과 규격 JSON이 처음과 일치했다. `scene_02__prompt_v1`은 계속 `size_mismatch`이고 결과는 17장 통과, 1장 탈락이었다. 발표에서 직접 재현하려면 사본의 PNG는 그대로 둔 채 매니페스트의 설명 필드만 바꾸고, `check_t01_candidates.py --root <사본 경로>`를 두 번 비교한다.

</details>

## 핵심 기술 원리 적용

### 8. 같은 장면의 모의 v1과 v3 점수는 어디서 어떻게 달라졌나요?

**답변** · “사막 관측소 v1은 4점, v3는 7점입니다. v3의 왼쪽 위 빛 때문에 조명이 0점에서 2점, 고운 종이 입자 때문에 재질이 1점에서 2점이 됐습니다. 팔레트와 구도 점수는 그대로입니다.”

**보여 줄 것** · [v1 PNG](../fixtures/t01_candidates/scene_04__prompt_v1.png)와 [v3 PNG](../fixtures/t01_candidates/scene_04__prompt_v3.png)를 나란히 띄우고 [v1 점수](../reviews/review_records.json#L638-L681), [v3 점수](../reviews/review_records.json#L784-L829)를 보여 줍니다.

<details>
<summary>코드와 자세한 근거</summary>

**추가로 열어 볼 곳** · [모의 v1 점수와 근거](../reviews/review_records.json#L638-L681) · [모의 v3 점수와 근거](../reviews/review_records.json#L784-L829). 그림을 같이 띄우고 아래 두 곳을 가리킨다.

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

**답변** · “사막 관측소 v3는 PNG 규격을 통과했고, 망원경과 돔이 둘 다 있고, 워터마크가 없습니다. 스타일은 7점으로 합격선 6점을 넘었습니다. 네 조건을 통과해 그 장면의 최종 카드로 뽑혔습니다.”

**보여 줄 것** · [v3 판정 한 행](review_summary.json#L193-L211)에서 `checks` 네 개가 모두 `true`이고 `decision`이 `select`인지 보여 줍니다. 그다음 [최종 카드](../outputs/final/scene_04__prompt_v3.png)를 엽니다.

<details>
<summary>코드와 자세한 근거</summary>

**추가로 열어 볼 곳** · [사막 관측소 v3 한 행](review_summary.json#L193-L211). `checks`의 참 네 개 → `style_score: 7` → `decision: "select"` 순서로 보여 준다.

**코드로 한 번 더 답하기** · [조건식](../scripts/review_t01_candidates.py#L159-L164)에서 v3의 기록을 대입하면 `True`, `2 == 2`, `not []`, `7 >= 6`이 모두 참이다. [장면별 최종 선택](review_summary.json#L313-L320)의 `scene_04`와 [실제 최종 PNG](../outputs/final/scene_04__prompt_v3.png)로 마무리한다.

- **보여 줄 자료** · [선별 요약](review_summary.json)에서 `scene_04__prompt_v3`의 `checks` 네 값, `style_score`, `decision`을 보여 준다. 각각 모두 참, 7점, `select`다. `selected_by_scene.scene_04`도 같은 ID이며, 결과는 [최종 PNG](../outputs/final/scene_04__prompt_v3.png)에 있다.
- **코드 설명** · [조건을 계산하는 부분](../scripts/review_t01_candidates.py#L153-L174)은 파일, 필수 요소, 금지 요소, 스타일 합격선을 각각 확인한다. [`decide()`](../scripts/review_t01_candidates.py#L179-L202)는 네 조건을 모두 통과한 후보끼리 비교하고, 동점이면 최신 버전을 우선한다. 장면 전체에 합격 후보가 없으면 재생성 대상으로 기록한다.

</details>

### 10. 실패 후보 한 건을 ID로 끝까지 추적할 수 있나요?

**답변** · “네. `scene_04__prompt_v1`입니다. 파일 규격은 맞았지만, 이미지 아래에 `SAMPLE` 워터마크가 있어 탈락했습니다. 최종으로 뽑힌 건 워터마크가 없는 v3입니다.”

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

**답변** · “AI가 제안한 **색상 검사**를 고쳤습니다. 두 색만 기준으로 삼던 방식에서, 두 색을 섞은 중간색도 인정하도록 바꿨습니다. **패키지 검증기**로 후보 PNG 18장의 색상 점수와 비율을 다시 계산해, 저장해 둔 값과 일치하는 걸 확인했습니다.”

**보여 줄 것** · [처음 기준과 수정 기준 한 행](QUALITY_REPORT.md#L42) → [수정한 색상 계산](../scripts/review_t01_candidates.py#L21-L39) → [재계산 코드](../scripts/validate_t01_package.py#L66-L70) → [검증 로그의 ‘규격과 팔레트 실측 일치’](validation.txt#L3).

<details>
<summary>코드와 자세한 근거</summary>

**추가로 열어 볼 곳** · [이전 기준과 변경 사유 한 행](QUALITY_REPORT.md#L39-L42) → [새로 계산하는 코드](../scripts/review_t01_candidates.py#L21-L39) → [실제 PNG에서 재계산한 검증 출력](validation.txt#L3-L4).

**쉽게 그려서 설명하기** · 종이에 ‘어두운 색 — 중간색 — 밝은 색’을 그린다. 기존 방식은 양 끝과 비교해서 가운데도 멀다고 셌고, 지금은 선 위에서 픽셀에 가장 가까운 색을 찾는다. 코드에서는 `projection`이 선 위의 위치, `distance_squared`가 그 위치까지의 거리다.

- **수정 원리** · [배경 그리기](../scripts/generate_t01_public_samples.py#L35-L43)는 행별로 대표색을 섞는다. [`palette_score()`](../scripts/review_t01_candidates.py#L21-L39)는 픽셀을 두 대표색 사이의 선분에 투영하고, RGB 거리 58 이내의 픽셀을 센다. 가까운 픽셀 비율이 80% 이상이면 2점, 60% 이상 80% 미만이면 1점, 60% 미만이면 0점이다.
- **확인할 출력** · [후보 검증 코드](../scripts/validate_t01_package.py#L52-L71)는 색 비율과 점수를 18장 모두 재계산한다. [검증 로그](validation.txt)에서 후보 18장의 규격·팔레트 실측 일치와 최종 6장 평균 7.50을 찾는다. [AI 제안 검증](QUALITY_REPORT.md#ai-제안-검증)에는 변경 이유와 기록을 일부러 바꾼 사본에서 검증이 실패한 사례도 있다. 구두 답변에서는 저장소 기록과 자신이 직접 재실행한 범위를 구분해서 말한다.

</details>

### 12. 합격선을 바꿔 검수·선별만 다시 실행하면 무엇이 달라지나요?

**답변** · “6점으로 해도 7점으로 해도 최종 카드는 같은 v3 여섯 장입니다. v1·v2는 모두 5점 이하이고 v3는 모두 7점 이상이라, 합격선을 7점으로 올려도 빠지는 카드가 없습니다.”

**보여 줄 것** · [6점에서 뽑힌 6장](review_summary.json#L313-L320)과 [7점에서 뽑힌 6장](review_summary_style7.json#L313-L320)을 나란히 엽니다. 두 판정의 실행 명령과 8점일 때 결과는 아래에 있습니다.

<details>
<summary>코드와 자세한 근거</summary>

**추가로 열어 볼 곳** · [6점 실행의 최종 ID](review_summary.json#L313-L320)와 [7점 실행의 최종 ID](review_summary_style7.json#L313-L320)를 나란히 연다. 같은 사막 관측소 v3에서 [6점 판정](review_summary.json#L193-L211)과 [7점 판정](review_summary_style7.json#L193-L211)의 `checks.style`이 둘 다 참인 것도 보여 준다.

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

**답변** · “사막 관측소 v3의 색상 2점은 코드가 계산했습니다. 기준에 드는 픽셀이 약 98.15%였기 때문입니다. 조명 2점은 사람이 확인하는 항목입니다. 기록에는 왼쪽 위에 빛이 보이고 아이콘 테두리가 유지됐다고 적혀 있습니다.”

**보여 줄 것** · [v3 검수 한 행](../reviews/review_records.json#L784-L829)에서 `palette: auto`와 `lighting: human`을 먼저 짚고, 팔레트 비율과 조명 근거를 각각 보여 줍니다.

<details>
<summary>코드와 자세한 근거</summary>

**추가로 열어 볼 곳** · [사막 관측소 v3 검수의 방식과 점수](../reviews/review_records.json#L784-L829) → [자동 팔레트 계산의 마지막 줄](../scripts/review_t01_candidates.py#L34-L39).

**화면에서 짚기** · `mode.style.palette: "auto"`와 `style_metrics.palette: 0.9814815521240234`를 읽는다. 이 값은 1,048,576개 픽셀 중 1,029,158개가 색상 기준 안에 들어왔다는 뜻이다. 이어서 `lighting: "human"`과 조명 근거를 보여 주며, 사진에서 왼쪽 위 밝은 부분과 또렷한 아이콘 테두리를 짚는다.

- **기록에서 가리킬 필드** · [후보 검수 기록](../reviews/review_records.json)의 `scene_04__prompt_v3`에서 `mode.style.palette`은 `auto`, `lighting`, `density`, `texture`는 `human`이다. `style_metrics.palette`는 계산한 비율, `style_scores.palette`는 그 비율을 점수화한 값, `human_style_scores.palette`는 별도로 기록한 사람의 팔레트 점수다. `style_rationale`에는 이미지의 어느 부분을 관찰했는지가 있다.
- **코드 설명** · [`prepare_reviews()`](../scripts/review_t01_candidates.py#L42-L72)는 자동 팔레트 점수와 비율을 채우고 사람 검수용 필드를 준비한다. 같은 후보 ID라도 PNG가 바뀌었는지는 파일 해시로 구분한다. [`review_is_complete()`](../scripts/review_t01_candidates.py#L84-L117)는 점수 범위와 필요한 지표·관찰 근거가 입력됐는지 확인한다.

</details>

### 14. 실제 ImageGen v1과 v3는 어떻게 달랐고, 프롬프트를 어디서 더 고치겠나요?

**답변** · “실제 ImageGen에서 사막 관측소 v1은 5점, v3는 8점입니다. v1에는 하단 제목과 보조 패널이 있었고, v3에서는 왼쪽 위 빛과 모래의 고운 질감이 눈에 띄었습니다. 더 구체적으로 지시하려면 ‘왼쪽 위에서 부드러운 호박색 빛’과 ‘하늘과 모래에 고운 종이 입자’를 적으면 됩니다. 실제 v2를 그렇게 다시 생성했을 때 4점에서 8점이 됐습니다.”

**보여 줄 것** · [서비스 v1 원본](../fixtures/service_candidates/scene_04__prompt_v1__service.png) · [서비스 v3 원본](../fixtures/service_candidates/scene_04__prompt_v3__service.png) · [v2를 다시 만들 때 추가한 문장](../fixtures/service_candidates_manifest.json#L54) · [세 결과의 점수 비교](QUALITY_REPORT.md#실제-이미지-생성-서비스-비교).

<details>
<summary>코드와 자세한 근거</summary>

**추가로 열어 볼 곳** · [실제 v1 입력 한 줄](../fixtures/service_candidates_manifest.json#L12) · [실제 v3 입력 한 줄](../fixtures/service_candidates_manifest.json#L40) · [조명·입자를 더 구체화한 v2 재생성 입력](../fixtures/service_candidates_manifest.json#L54). 같은 차이를 아래 이미지에서 짚는다.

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
