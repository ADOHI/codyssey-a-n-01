# A-N-01 동료평가 증거 가이드

장면 브리프를 입력으로 받아 Pillow로 모의 카드 18장을 그리고, 파일 검사와 이미지 검수 기록을 합쳐 최종 카드 6장을 고르는 프로젝트다. 사막 관측소(`scene_04`)를 예로 삼으면 같은 후보가 생성, 검사, 선별을 거치는 과정을 한 번에 설명할 수 있다. [최종 카드](../outputs/final/) · [워크플로 개요](../README.md)

## 제출물 확인

| 보여 줄 자료 | 확인할 내용 |
| --- | --- |
| [장면 브리프](../fixtures/t01_briefs.json) · [v1](../prompts/v1.txt) · [v2](../prompts/v2.txt) · [v3](../prompts/v3.txt) · [변경 이력](../prompts/CHANGES.md) | 장면 6건에 ID, 목적, 필수·금지 요소, 스타일 규칙이 있다. 템플릿 세 버전의 변경점과 기대 효과를 확인할 수 있다. |
| [모의 후보 PNG](../fixtures/t01_candidates/) · [모의 후보 매니페스트](../fixtures/t01_candidates_manifest.json) | PNG 18장과 목록 18건을 `asset_id`와 파일 경로로 대조한다. 장면, 버전, 모델, 시드 또는 요청 ID, 생성 시각, 출처, 라이선스와 `expected_sample_issue`를 확인한다. 오류 예시가 아닌 후보의 오류 필드는 `null`이다. |
| [규격 검사](spec_check.json) · [후보별 검수](../reviews/review_records.json) · [선별 요약](review_summary.json) · [최종 PNG](../outputs/final/) | 후보 18건에 검사와 검수 기록이 있고, 선택된 원본은 장면마다 한 장씩 총 6장이다. |
| [서비스 이미지](../fixtures/service_candidates/) · [서비스 매니페스트](../fixtures/service_candidates_manifest.json) · [서비스 검수](../reviews/service_review_records.json) | 사막 관측소의 세 버전과 v2 재생성본을 합쳐 4건이다. 같은 ID로 원본, 실제 입력 문장, 검수 점수를 찾을 수 있다. |
| [품질 보고서](QUALITY_REPORT.md) · [실행 안내](../README.md#설치) · [서비스 사용 조건](../README.md#실제-서비스-비교) | 보고서의 검수 기준, 버전 비교, 선택 근거, 실패 분석, AI 제안 검증을 확인한다. README에는 설치·재실행 방법과 서비스 이용 조건 확인 기록이 있다. |

검수 기준과 브리프는 [초기 커밋 `e07ec31`](https://github.com/hollith7-web/codyssey-a-n-01/commit/e07ec31)에 있고, 후보 PNG와 실행 코드는 그 뒤의 [구현 커밋 `a09ff57`](https://github.com/hollith7-web/codyssey-a-n-01/commit/a09ff57)에 있다. 기준을 언제 정했는지는 날짜를 외우기보다 이 두 커밋의 순서와 변경 파일로 보여 준다.

## 코드에서 보여 줄 부분

| 설명할 부분 | 열어 볼 코드와 설명 |
| --- | --- |
| 브리프와 프롬프트 | [`t01.py`](../scripts/t01.py#L71-L104)의 `read_prompt()`는 자연어 본문과 `[render]` 설정을 나눈다. `prompt_variables()`는 브리프의 주제, 색, 요소 등을 템플릿에 넣을 값으로 만든다. Pillow 생성기는 브리프와 렌더 설정을 사용하고, ImageGen 비교에는 채운 자연어 문장을 사용한다. |
| 생성과 시드 | [생성 루프](../scripts/generate_t01_public_samples.py#L217-L261)의 `seed` 계산과 `random.Random(seed)` 호출을 가리킨다. 기본식은 `4100 + 장면 번호 × 10 + 버전 번호`라서 사막 관측소 v3는 `4143`이다. 이 난수 생성기를 중심 도형의 이동, 아이콘의 위치, 질감의 점에 사용한다. 같은 설정과 환경에서 다시 생성하면 같은 후보를 만드는 구조다. |
| 이미지 규격 | [`inspect_image()`](../scripts/check_t01_candidates.py#L9-L21)는 Pillow로 파일을 열어 PNG, 1024×1024, RGB/RGBA를 확인한다. [호출부](../scripts/check_t01_candidates.py#L23-L39)가 매니페스트에서 가져오는 후보 정보는 `filename`이다. 검사 결과로 기록된 `scene_02__prompt_v1`의 `size_mismatch`는 실제 768×1024 크기에서 나온다. |
| 점수와 최종 선택 | [`score_reviews()`와 `decide()`](../scripts/review_t01_candidates.py#L129-L193)는 후보 ID로 규격 검사와 검수 기록을 연결한다. 규격 통과, 필수 요소 2개, 금지 요소 0개, 스타일 합격선의 네 조건을 모두 만족한 후보 중 장면별 최고점을 고른다. 동점이면 최신 프롬프트 버전을 우선한다. |
| 작성 범위 | 후보 렌더링은 과제에서 제공한 공개 생성 규칙과 뼈대 코드에서 출발했고 구현에는 AI를 사용했다. 평가에서는 [커밋별 변경 내용](../README.md#제작과-수정-이력)을 열고, 직접 수행한 실행·확인·판단 범위를 실제 작업에 맞춰 설명한다. 저장소에 남긴 관찰의 출처는 검수 기록의 `review_provenance`에서 확인한다. |

## 사막 관측소로 판정 설명하기

| 모의 후보 | 팔레트 | 조명 | 구도 밀도 | 재질 | 합계 |
| --- | ---: | ---: | ---: | ---: | ---: |
| [v1](../fixtures/t01_candidates/scene_04__prompt_v1.png) | 2 | 0 | 1 | 1 | 4/8 |
| [v3](../fixtures/t01_candidates/scene_04__prompt_v3.png) | 2 | 2 | 1 | 2 | 7/8 |

v3에서는 왼쪽 위 조명이 보이고 고운 종이 입자가 드러나 조명과 재질 점수가 올랐다. 망원경과 돔 기호가 오른쪽에 모인 배치는 구도 점수 1점에 반영됐다. 팔레트는 두 후보 모두 자동 측정 비율이 80% 이상이라 2점이다. 코드 점수는 `style_scores.palette`, 측정 비율은 `style_metrics.palette`, 별도로 기록한 사람의 팔레트 점수는 `human_style_scores.palette`에서 찾는다. 조명·구도·재질의 관찰 근거는 `style_rationale`에 있다. [후보별 점수와 근거](../reviews/review_records.json) · [색상 계산 코드](../scripts/review_t01_candidates.py#L19-L37)

실패 사례를 보여 줄 때는 `scene_04__prompt_v1`을 [매니페스트](../fixtures/t01_candidates_manifest.json), [원본 PNG](../fixtures/t01_candidates/scene_04__prompt_v1.png), [검수 기록](../reviews/review_records.json), [선별 요약](review_summary.json)에서 검색한다. 원본 하단의 `SAMPLE`은 **금지 요소 검수**에 기록되고, 규격을 통과한 상태에서도 탈락한다. 같은 장면의 `scene_04__prompt_v3`는 PNG 규격에 맞고, 필수 요소가 둘 다 보이며, 금지 요소가 없고, 스타일 7점으로 합격해 최종 선택에 기록됐다. [조치와 최종 결과](QUALITY_REPORT.md#실패-분석)

## 재실행과 AI 제안 검증

**팔레트 기준을 바꾼 사례.** 초기 AI 제안은 픽셀마다 두 대표색 중 가까운 한 색과 비교했다. 배경 생성기가 두 색으로 그라데이션을 만들기 때문에 정상 중간색도 이탈로 집계됐다. 현재 코드는 두 RGB 색 사이의 선분에서 가장 가까운 점을 찾아 거리를 잰다. 변경 결과는 `validate_t01_package.py`의 후보 검사로 확인할 수 있다. 후보 18장의 팔레트 점수와 비율을 실제 PNG에서 다시 계산해 기록값과 맞아야 통과한다. [AI 제안 검증 기록](QUALITY_REPORT.md#ai-제안-검증) · [후보 재검증 코드](../scripts/validate_t01_package.py#L47-L66) · [저장된 실행 출력](validation.txt)

**합격선만 바꿔 보기.** 제출 기록이 있는 체크아웃에서 저장소 루트를 기준으로 아래 명령을 실행한다. 7점 결과는 별도 파일과 폴더에 기록된다. 평가자가 다른 합격선을 지정하면 7점 명령의 숫자와 출력 경로를 함께 바꿔 실행한다.

```powershell
python -X utf8 scripts/review_t01_candidates.py --style-min 6
python -X utf8 scripts/review_t01_candidates.py --style-min 7 --output reports/review_summary_style7.json --final-dir outputs/final_style7
python -X utf8 scripts/validate_t01_package.py --style-min 6
```

[6점 요약](review_summary.json)과 [7점 요약](review_summary_style7.json)의 `candidates[].checks`와 `selected_by_scene`을 비교한다. 두 합격선 모두 통과 후보와 최종 선택이 같은 v3 6장이다. v1·v2는 최고 5점이고 v3는 최저 7점이라 두 합격선 사이에 점수를 가진 후보가 없다. 최종 카드 평균은 7.50/8점이다. [패키지 검증 기록](validation.txt)

**ImageGen 결과에서 프롬프트 차이 설명하기.** 사막 관측소 [서비스 v1](../fixtures/service_candidates/scene_04__prompt_v1__service.png)은 하단 제목과 작은 보조 패널에 시선이 나뉘어 5점이었다. [서비스 v3](../fixtures/service_candidates/scene_04__prompt_v3__service.png)는 윤곽 대비와 왼쪽 위 조명, 고운 입자 지시를 포함했고, 망원경과 돔의 윤곽, 사구 질감과 빛이 보여 8점이었다. 조명과 재질을 더 분명하게 만들 방법은 방향·색과 질감이 들어갈 위치를 구체화하는 것이다. 실제 v2 재생성에서는 왼쪽 위의 부드러운 호박색 빛과 하늘·사구의 미세한 입자를 지정한 결과 4점에서 8점으로 바뀌었다. 서비스에서는 시드가 제공되지 않아 저장된 입력과 원본으로 비교한다. [실제 요청 문장](../fixtures/service_candidates_manifest.json) · [서비스 후보별 검수](../reviews/service_review_records.json) · [품질 보고서의 서비스 비교](QUALITY_REPORT.md#실제-이미지-생성-서비스-비교)
