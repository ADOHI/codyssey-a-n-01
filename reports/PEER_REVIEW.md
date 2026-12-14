# A-N-01 동료평가 문항별 가이드

코디세이 A-N-01의 9번 동료평가 항목을 평가 순서대로 풀어 쓴 가이드다. 각 문항에는 구두 답변 예시, 화면에서 보여 줄 증거, 관련 코드가 들어 있다. 답변 예시는 저장소에서 확인되는 동작을 설명한다. 구현에 AI를 사용했고, 직접 실행하거나 판단한 범위는 평가에서 실제 경험대로 설명한다.

**프로젝트 한 문장** · 장면 브리프와 버전별 설정으로 Pillow 후보 18장을 만들고, 자동 검사와 이미지 검수 기록을 합쳐 장면마다 최종 카드 한 장씩을 고른다.

## 기능 동작 검증

### 1. 장면 브리프 6건과 프롬프트 세 버전은 어디에 있나요?

**답변 예시** · “장면 브리프는 JSON으로 관리합니다. 장면마다 주제·두 가지 대표색·중심 도형, 필수 요소, 금지 요소, 스타일 규칙을 둡니다. v1은 기본 구성이고, v2에서는 아이콘 외곽선과 대비를 늘렸고, v3에서는 왼쪽 위 조명과 종이 질감을 더했습니다.”

- **화면에서 보여 줄 것** · [브리프](../fixtures/t01_briefs.json)에서 `scene_04`를 찾는다. `purpose`는 장면의 목적과 그리기 설정을 묶고, `required_elements`의 망원경·관측 돔은 각각 삼각형·원으로 그려진다. [v1](../prompts/v1.txt), [v2](../prompts/v2.txt), [v3](../prompts/v3.txt)의 `[render]` 아래와 [변경 이력](../prompts/CHANGES.md)을 비교한다.
- **코드 설명** · [`briefs_check()`](../scripts/validate_t01_package.py#L22-L39)는 장면마다 `scene_id`, `purpose`, `required_elements`, `forbidden_elements`, `style_rules`가 있는지 확인한다. [`prompts_check()`](../scripts/validate_t01_package.py#L42-L49)는 버전·장면 조합마다 템플릿을 파싱하고 변경 이력 파일에 내용이 있는지 확인한다.

### 2. 후보 PNG 18장과 매니페스트 18건은 어떻게 대응하나요?

**답변 예시** · “장면 6개와 버전 3개를 조합해 후보 18장을 만듭니다. `scene_04__prompt_v3` 같은 후보 ID를 파일 이름과 매니페스트의 키로 같이 사용해서, 같은 후보의 파일과 생성 정보를 연결합니다.”

- **화면에서 보여 줄 것** · [후보 폴더](../fixtures/t01_candidates/)에서 [사막 관측소 v3 PNG](../fixtures/t01_candidates/scene_04__prompt_v3.png)를 열고, [매니페스트](../fixtures/t01_candidates_manifest.json)에서 같은 ID를 찾는다. 이 행에 장면, 버전, 상대 파일 경로, 모델, 시드 또는 요청 ID, 생성 시각, 출처, 라이선스, 예시 오류가 기록된다. 사막 관측소 v3의 시드는 `4143`이고 예시 오류는 `null`이다.
- **코드 설명** · [`ASSETS`와 경로 상수](../scripts/t01.py#L8-L23)가 후보 ID 형식을 정한다. [생성기의 파일·목록 저장부](../scripts/generate_t01_public_samples.py#L263-L283)가 PNG와 메타데이터를 함께 남긴다. [`load_manifest()`](../scripts/t01.py#L68-L76)는 후보 ID에 맞는 장면·버전·파일 경로를 검사하고, [`candidates_check()`](../scripts/validate_t01_package.py#L52-L71)는 실제 PNG 목록과 매니페스트가 일대일로 맞는지 확인한다.

### 3. 검사·검수·최종 카드·서비스 결과를 어디서 확인하나요?

**답변 예시** · “모의 후보의 파일 규격은 `spec_check.json`, 이미지 검수와 점수는 `review_records.json`, 합격 조건과 선택 결과는 `review_summary.json`으로 나뉘어 있습니다. 최종 PNG는 6장입니다. 서비스 비교에는 사막 관측소 v1~v3와 v2 재생성본을 합쳐 별도로 4장이 있습니다.”

- **모의 후보를 찾는 순서** · [규격 검사 18건](spec_check.json) → [검수 18건](../reviews/review_records.json) → [후보 판정과 장면별 선택](review_summary.json) → [최종 PNG 6장](../outputs/final/). 각 JSON의 `asset_id`를 검색하면 같은 이미지의 기록을 이어 볼 수 있다.
- **서비스 후보를 찾는 순서** · [서비스 매니페스트](../fixtures/service_candidates_manifest.json)에서 실제 입력 문장과 파일 경로를 확인한 뒤, [서비스 원본](../fixtures/service_candidates/)과 [서비스 검수 기록](../reviews/service_review_records.json)을 같은 ID로 찾는다. 서비스 후보는 비교 실험에 쓰고, 최종 6장은 모의 후보에서 선별한다.
- **코드 설명** · [`check_candidates()`](../scripts/check_t01_candidates.py#L26-L45)가 규격 보고서를 쓴다. [`run_review()`](../scripts/review_t01_candidates.py#L220-L247)가 선별 요약을 쓰고 [`copy_final()`](../scripts/review_t01_candidates.py#L205-L217)이 원본 후보 파일을 최종 폴더로 복사한다.

### 4. 점수 기준을 먼저 정했다는 증거와 재실행 안내는 어디에 있나요?

**답변 예시** · “초기 커밋에 장면 브리프와 검수 기준이 먼저 들어갔고, 이후 구현 커밋에 PNG 후보가 추가됐습니다. 품질 보고서에서 초기 기준과 변경 이유를 확인할 수 있고, README 순서대로 설치부터 패키지 검증까지 재실행할 수 있습니다.”

- **커밋 증거** · [초기 기준 `e07ec31`](https://github.com/hollith7-web/codyssey-a-n-01/commit/e07ec31) → [팔레트 기준과 렌더 수정 `a9f4445`](https://github.com/hollith7-web/codyssey-a-n-01/commit/a9f4445) → [생성·검사 구현과 후보 PNG `a09ff57`](https://github.com/hollith7-web/codyssey-a-n-01/commit/a09ff57). 커밋의 변경 파일을 보여 주면 기준과 결과물의 순서를 설명할 수 있다.
- **보고서와 실행 안내** · [검수 기준](QUALITY_REPORT.md#검수-기준), [버전 비교](QUALITY_REPORT.md#버전-비교), [선택 근거](QUALITY_REPORT.md#선택-근거), [실패 분석](QUALITY_REPORT.md#실패-분석), [AI 제안 검증](QUALITY_REPORT.md#ai-제안-검증)이 있다. [설치](../README.md#설치)와 [후보 생성·선별](../README.md#후보-생성과-선별)에 각 단계의 명령이 있다.
- **서비스 사용 조건** · [README의 서비스 비교](../README.md#실제-서비스-비교)는 2026-12-08에 확인한 플랜별 한도와 적용 약관을 안내하며, 이 실험은 내장 ImageGen에서 별도 API 키나 추가 구매 없이 실행했다고 기록한다.
- **코드 설명** · [`report_check()`](../scripts/validate_t01_package.py#L102-L124)는 품질 보고서의 필수 절과 서로 다른 원인의 실패 사례를 확인한다. 기준이 후보보다 먼저 커밋됐는지는 위 Git 기록으로 확인한다.

## 코드 구조 및 설계

### 5. 생성기·브리프 변수·검사·선별을 어디서 설명하고, AI 사용 범위는 어떻게 밝히나요?

**답변 예시** · “과제에서 제공한 공개 생성 규칙과 뼈대 코드에서 출발했고, 구현에는 AI를 사용했습니다. 코드는 입력 읽기, Pillow 렌더링, 파일 검사, 후보 선별 흐름으로 설명할 수 있습니다. 직접 실행하거나 확인한 작업은 실제로 한 범위를 말씀드리겠습니다.”

| 평가자에게 열어 줄 코드 | 그 자리에서 설명할 동작 |
| --- | --- |
| [`read_prompt()`와 `prompt_variables()`](../scripts/t01.py#L79-L113) | `read_prompt()`가 자연어 본문과 `[render]` 설정을 나눈다. 브리프의 주제·색상·필수 및 금지 요소 같은 값은 `prompt_variables()`를 통해 자연어 템플릿에 넣을 수 있다. |
| [모의 생성 루프](../scripts/generate_t01_public_samples.py#L228-L283) · [`render_candidate()`](../scripts/generate_t01_public_samples.py#L176-L216) | 루프가 장면과 버전을 정해 대표색·중심 도형·아이콘·렌더 설정을 넘긴다. 렌더러가 배경과 도형을 그린 뒤 질감, 대비, 조명을 적용한다. |
| [`inspect_image()`](../scripts/check_t01_candidates.py#L11-L23) | 실제 파일을 열어 포맷·크기·색상 모드를 읽고, 실패 이유와 통과 여부를 반환한다. |
| [`score_reviews()`와 `decide()`](../scripts/review_t01_candidates.py#L136-L202) | 후보 ID로 규격 결과와 검수 기록을 모아 조건별 결과를 만든다. 네 조건을 통과한 후보 중 장면별 최고점 한 장을 고른다. |

[Git 변경 이력](../README.md#제작과-수정-이력)에는 기준 초안, 구현, 검수 반영, 최종 검증이 차례로 있다. 개인 기여를 물으면 직접 확인한 증거만 제시하고, 저장소에 기록된 검수의 출처는 `review_provenance`에서 읽는다.

### 6. 시드는 어디서 만들고, 왜 같은 후보를 다시 생성할 수 있나요?

**답변 예시** · “후보 시드는 기본값 4100에 장면 번호의 10배와 버전 번호를 더합니다. 사막 관측소 v3는 4143입니다. 후보마다 그 시드로 `random.Random` 객체를 새로 만든 뒤 같은 순서로 위치와 질감 값을 뽑아서, 같은 설정과 실행 환경이면 이미지를 재현할 수 있습니다.”

- **코드에서 가리킬 줄** · [시드 공식과 난수 객체 생성](../scripts/generate_t01_public_samples.py#L249-L267)에서 `seed = ...`와 `random.Random(seed)`를 같이 보여 준다. [렌더러](../scripts/generate_t01_public_samples.py#L176-L216)는 시드가 적용된 난수를 중심 위치 이동, 아이콘 배치, 질감에 사용한다. [매니페스트](../fixtures/t01_candidates_manifest.json)의 `seed_or_request_id`에서 실제 값을 확인할 수 있다.
- **재현 범위** · [README 재현 조건](../README.md#후보-생성과-선별)에 동일 환경의 바이트 비교와 환경 차이가 있을 때의 픽셀 허용 범위가 있다. 버전별 시드가 다르므로 위치 차이에는 난수도 영향을 준다. ImageGen은 서비스에서 시드를 제공하지 않아 입력 문장과 저장된 원본을 근거로 비교한다.

### 7. 규격 검사에서 매니페스트의 예시 오류 필드를 읽나요?

**답변 예시** · “매니페스트에서 검사기에 넘기는 건 후보의 파일 경로입니다. Pillow가 그 파일을 열어 실제 규격을 판정합니다. 예시 오류 라벨을 지우거나 바꿔도 파일이 그대로면 규격 판정은 같습니다.”

- **코드에서 가리킬 줄** · [`check_candidates()`](../scripts/check_t01_candidates.py#L26-L42)는 `manifest[asset]["filename"]`으로 파일을 찾아 [`inspect_image()`](../scripts/check_t01_candidates.py#L11-L23)에 넘긴다. 그 함수는 이미지 파일의 `size`, `mode`, `format`만 읽는다. [생성기](../scripts/generate_t01_public_samples.py#L251-L278)는 오류 설명을 목록에 남기며, [패키지 검증기](../scripts/validate_t01_package.py#L52-L71)는 그 필드가 목록에 있는지 확인한다.
- **실행 증거** · 후보 사본에서 정상 파일 하나에 가짜 오류 설명을 넣고, 원래 크기 오류 후보에 있던 설명을 지운 뒤 규격 검사 명령을 다시 실행했다. 표준 출력과 규격 JSON이 처음과 일치했다. `scene_02__prompt_v1`은 계속 `size_mismatch`이고 결과는 17장 통과, 1장 탈락이었다. 발표에서 직접 재현하려면 사본의 PNG는 그대로 둔 채 매니페스트의 설명 필드만 바꾸고, `check_t01_candidates.py --root <사본 경로>`를 두 번 비교한다.

## 핵심 기술 원리 적용

### 8. 같은 장면의 모의 v1과 v3 점수는 어디서 어떻게 달라졌나요?

**답변 예시** · “사막 관측소 v1은 4점이고 v3는 7점입니다. v3에서 조명은 0점에서 2점, 재질은 1점에서 2점이 됐습니다. 두 버전 모두 지정 색상에 가까운 픽셀이 충분하고, 아이콘 배치의 여백은 개선 폭이 작아서 팔레트와 구도 점수는 같았습니다.”

| 스타일 항목 | v1 | v3 | 비교할 근거 |
| --- | ---: | ---: | --- |
| 팔레트 | 2 | 2 | 유사 픽셀 비율 약 97.02%와 98.15%로 둘 다 2점 구간이다. |
| 조명 | 0 | 2 | v1에서는 왼쪽 위 광원이 약하고 v3에서는 부드러운 빛과 아이콘 윤곽이 보인다. |
| 구도 밀도 | 1 | 1 | v3에서도 두 아이콘이 오른쪽에 모여 있다. |
| 재질 | 1 | 2 | v1의 비교적 굵은 점과 v3의 고운 종이 입자를 비교한다. |

- **보여 줄 자료** · [모의 v1 PNG](../fixtures/t01_candidates/scene_04__prompt_v1.png), [모의 v3 PNG](../fixtures/t01_candidates/scene_04__prompt_v3.png), [v1 설정](../prompts/v1.txt), [v3 설정](../prompts/v3.txt), [후보별 검수](../reviews/review_records.json). 검수 파일에서 `scene_04__prompt_v1`과 `scene_04__prompt_v3`을 찾아 `style_scores`, `style_metrics`, `style_rationale`을 비교한다.
- **코드 설명** · [`draw_noise()`, `apply_contrast()`, `apply_light()`](../scripts/generate_t01_public_samples.py#L108-L143)는 점·종이 효과와 대비·광원을 적용한다. [렌더러의 적용 순서](../scripts/generate_t01_public_samples.py#L197-L216)도 함께 가리킨다.

### 9. 최종 카드 한 장을 어떤 판정 근거로 골랐나요?

**답변 예시** · “사막 관측소 v3은 규격을 통과했고, 망원경과 돔 두 요소가 모두 보이며, 금지 요소가 없습니다. 스타일 7점으로 합격선 6점을 넘어서 최종 카드로 기록됐습니다.”

- **보여 줄 자료** · [선별 요약](review_summary.json)에서 `scene_04__prompt_v3`의 `checks` 네 값, `style_score`, `decision`을 보여 준다. 각각 모두 참, 7점, `select`다. `selected_by_scene.scene_04`도 같은 ID이며, 결과는 [최종 PNG](../outputs/final/scene_04__prompt_v3.png)에 있다.
- **코드 설명** · [조건을 계산하는 부분](../scripts/review_t01_candidates.py#L153-L174)은 파일, 필수 요소, 금지 요소, 스타일 합격선을 각각 확인한다. [`decide()`](../scripts/review_t01_candidates.py#L179-L202)는 네 조건을 모두 통과한 후보끼리 비교하고, 동점이면 최신 버전을 우선한다. 장면 전체에 합격 후보가 없으면 재생성 대상으로 기록한다.

### 10. 실패 후보 한 건을 ID로 끝까지 추적할 수 있나요?

**답변 예시** · “사막 관측소 v1은 PNG 규격을 통과했지만 원본 아래쪽에 `SAMPLE`이 보였습니다. 검수 기록에 워터마크가 들어 있고, 선별 요약에서 금지 요소 조건이 실패합니다. 같은 장면의 선택 결과는 워터마크가 없는 v3입니다.”

1. [매니페스트](../fixtures/t01_candidates_manifest.json)에서 `scene_04__prompt_v1`과 파일 경로를 확인한다.
2. [모의 v1 PNG](../fixtures/t01_candidates/scene_04__prompt_v1.png) 하단을 보여 준다. [규격 결과](spec_check.json)에서는 같은 ID의 `spec_pass`가 참이다.
3. [검수 기록](../reviews/review_records.json)의 `forbidden_found`에서 워터마크를 확인한다. [선별 요약](review_summary.json)에는 금지 요소 조건 실패와 스타일 4점 미달이 함께 기록돼 있다.
4. [실패 분석](QUALITY_REPORT.md#실패-분석)에서 해당 후보의 제외와 같은 장면 v3 선택을 연결한다. [선별 코드](../scripts/review_t01_candidates.py#L153-L202)는 여러 실패 조건을 각각 기록한다.

## 심층 인터뷰

### 11. 수정한 AI 제안 하나와, 수정 결과를 확인한 검사는 무엇인가요?

**답변 예시** · “팔레트 점수 초안은 픽셀을 두 대표색 중 가까운 색과 비교했습니다. 그런데 배경 코드가 두 색을 섞어서 그리기 때문에 정상적인 중간색도 이탈로 잡혔습니다. 현재는 두 대표색을 잇는 RGB 선분에서 가장 가까운 색과 비교합니다. 검증기는 실제 PNG에서 수치를 다시 계산해 저장된 결과와 대조합니다.”

- **수정 원리** · [배경 그리기](../scripts/generate_t01_public_samples.py#L35-L43)는 행별로 대표색을 섞는다. [`palette_score()`](../scripts/review_t01_candidates.py#L21-L39)는 픽셀을 두 대표색 사이의 선분에 투영하고, RGB 거리 58 이내의 픽셀을 센다. 가까운 픽셀 비율이 80% 이상이면 2점, 60% 이상 80% 미만이면 1점, 60% 미만이면 0점이다.
- **확인할 출력** · [후보 검증 코드](../scripts/validate_t01_package.py#L52-L71)는 색 비율과 점수를 18장 모두 재계산한다. [검증 로그](validation.txt)에서 후보 18장의 규격·팔레트 실측 일치와 최종 6장 평균 7.50을 찾는다. [AI 제안 검증](QUALITY_REPORT.md#ai-제안-검증)에는 변경 이유와 기록을 일부러 바꾼 사본에서 검증이 실패한 사례도 있다. 구두 답변에서는 저장소 기록과 자신이 직접 재실행한 범위를 구분해서 말한다.

### 12. 합격선을 바꿔 검수·선별만 다시 실행하면 무엇이 달라지나요?

**답변 예시** · “6점과 7점 기준에서 통과 후보와 최종 선택이 모두 같은 v3 여섯 장입니다. v1·v2의 최고점은 5점이고 v3 최저점은 7점이라, 6점에서 7점으로 올려도 새로 빠지는 후보가 없습니다. 후보 한 장에 적용하는 합격선과 최종 여섯 장에 적용하는 평균 7점은 별개입니다.”

저장소 루트에서 기존 후보와 검수 기록을 두고 다음 명령을 실행한다. 평가자가 다른 점수를 지정하면 `--style-min` 값과 별도 출력 경로를 함께 바꾼다. Windows에서 `python` 대신 `py`를 쓰는 환경이라면 명령의 첫 단어만 바꾼다.

```powershell
python -X utf8 scripts/review_t01_candidates.py --style-min 6
python -X utf8 scripts/review_t01_candidates.py --style-min 7 --output reports/review_summary_style7.json --final-dir outputs/final_style7
```

- **비교할 곳** · [6점 요약](review_summary.json)과 [7점 요약](review_summary_style7.json)에서 `style_min`, 후보별 `checks`와 `decision`, `selected_by_scene`을 나란히 본다. 합격선 필드와 사유 문구에는 각 실행의 숫자가 들어가며 판정과 최종 ID는 일치한다.
- **코드 설명** · [CLI 옵션](../scripts/review_t01_candidates.py#L250-L268)이 임계값과 출력 위치를 받는다. [후보 합격 조건](../scripts/review_t01_candidates.py#L153-L165)의 `score >= style_min`이 해당 점수를 사용한다. [최종 패키지 검증](../scripts/validate_t01_package.py#L74-L99)은 최종 평균을 별도로 검사한다.

### 13. 코드가 매긴 점수와 사람이 판단한 점수는 어떻게 구분하나요?

**답변 예시** · “사막 관측소 v3에서 팔레트 2점은 계산 결과입니다. 기준 안에 든 픽셀이 약 98.15%라서 2점 구간에 들어갔습니다. 조명 2점의 근거는 왼쪽 위 빛과 아이콘 윤곽이 함께 보인다는 관찰입니다.”

- **기록에서 가리킬 필드** · [후보 검수 기록](../reviews/review_records.json)의 `scene_04__prompt_v3`에서 `mode.style.palette`은 `auto`, `lighting`, `density`, `texture`는 `human`이다. `style_metrics.palette`는 계산한 비율, `style_scores.palette`는 그 비율을 점수화한 값, `human_style_scores.palette`는 별도로 기록한 사람의 팔레트 점수다. `style_rationale`에는 이미지의 어느 부분을 관찰했는지가 있다.
- **코드 설명** · [`prepare_reviews()`](../scripts/review_t01_candidates.py#L42-L72)는 자동 팔레트 점수와 비율을 채우고 사람 검수용 필드를 준비한다. 같은 후보 ID라도 PNG가 바뀌었는지는 파일 해시로 구분한다. [`review_is_complete()`](../scripts/review_t01_candidates.py#L84-L117)는 점수 범위와 필요한 지표·관찰 근거가 입력됐는지 확인한다.

### 14. 실제 ImageGen v1과 v3는 어떻게 달랐고, 프롬프트를 어디서 더 고치겠나요?

**답변 예시** · “서비스 v1은 5점이었고 따로 나뉜 보조 요소와 제목 때문에 구도가 분산됐습니다. 서비스 v3은 8점으로, 왼쪽 위의 따뜻한 빛과 하늘·사구의 입자가 보이고 망원경과 돔이 좌우로 분리됐습니다. 조명과 재질을 강화하려면 빛의 방향과 색, 입자가 들어갈 위치를 문장으로 구체화할 수 있습니다.”

| 서비스 후보 | 저장된 관찰 | 스타일 점수 |
| --- | --- | ---: |
| [v1](../fixtures/service_candidates/scene_04__prompt_v1__service.png) | 하단 제목과 보조 패널이 시선을 나눔. 밝은 지평선은 있지만 왼쪽 위 광원이 분명하지 않음. | 5/8 |
| [v3](../fixtures/service_candidates/scene_04__prompt_v3__service.png) | 왼쪽 위의 빛, 하늘과 사구의 잔입자, 두 주요 사물의 간격과 윤곽이 보임. | 8/8 |
| [v2 재생성](../fixtures/service_candidates/scene_04__prompt_v2__service_r2.png) | 왼쪽 위의 부드러운 호박색 빛과 하늘·사구의 미세한 종이 입자를 지정한 뒤, 원래 v2의 4점에서 8점으로 바뀜. | 8/8 |

- **문구와 근거** · [실제 요청 문장](../fixtures/service_candidates_manifest.json)의 `prompt_text`에서 v1과 v3의 대비, 조명, 재질 지시를 비교한다. [서비스 검수](../reviews/service_review_records.json)의 `required_met`, `forbidden_found`, `style_rationale`을 원본과 함께 보여 준다. 두 버전 모두 필수 요소가 기록됐고 금지 요소 목록은 비어 있어, 기록상 차이는 주로 스타일에서 나타났다. [서비스 버전 비교](QUALITY_REPORT.md#실제-이미지-생성-서비스-비교)
- **코드와 실험 범위** · [`read_prompt()`](../scripts/t01.py#L79-L100)는 서비스에 보낸 자연어 본문과 Pillow 렌더 지시를 구분한다. [README의 서비스 절차](../README.md#실제-서비스-비교)는 `[render]` 위의 문장을 전송한 방식을 설명한다. 서비스에서 시드를 제공하지 않았으므로, 각 결과는 저장된 입력과 PNG를 근거로 설명한다.
