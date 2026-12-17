# 해답 — SEA THE ANSWER

**정호영(cxo-ca) · LLM Agent / 백엔드**  
동국대학교 캡스톤디자인 4팀 · **2026년 12월 17일 최종보고서 및 발표 완료**

해답은 선원이 해사 규정과 운항 기록을 조회하고, 근거와 계산 조건을 확인하며, 보고서 초안을 작성할 수 있는 업무지원 시스템입니다. 이 개인 포크의 `main`은 기여 기록을 담고 있습니다. 설치·실행은 [팀 저장소 README](https://github.com/dudco/sea-the-answer#readme)를 참고하세요.

[프로필](https://github.com/cxo-ca) · [팀 저장소](https://github.com/dudco/sea-the-answer) · [작성한 PR 목록](https://github.com/dudco/sea-the-answer/pulls?q=is%3Apr+author%3Acxo-ca) · [시스템 구조](https://github.com/dudco/sea-the-answer/blob/51c8e5b2413317a2845851e031b3ab1b2869a785/docs/architecture.md)

## 개인 기여

팀 저장소에 병합된 제 PR 12건을 작업 영역별로 정리했습니다.

| 영역 | 구현한 내용 | 팀에 병합된 PR |
|---|---|---|
| 업무지원 MVP | 문서 검색·근거 확인·운항 계산·보고서 저장 API와 화면 흐름을 연결했습니다. | [#1](https://github.com/dudco/sea-the-answer/pull/1) |
| API·데이터베이스 | API를 FastAPI로 전환하고 PostgreSQL 초기 스키마와 SQLite 이전 도구를 구성했습니다. 일관된 백업, 복구 중 요청 차단, 동시 수정 시 버전 충돌 검사도 적용했습니다. | [#7](https://github.com/dudco/sea-the-answer/pull/7) |
| LLM 연동과 근거 검증 | OpenAI 호환 모델 연결과 공급자별 인증을 구성했습니다. JSON 형식·근거 ID·원문 인용을 검증하고, 생성에 실패했을 때 원문 발췌를 제공하는 흐름을 보완했습니다. | [#13](https://github.com/dudco/sea-the-answer/pull/13) · [#20](https://github.com/dudco/sea-the-answer/pull/20) |
| 계정과 서버 권한 | 선원·관리자 개인 로그인, 최초 비밀번호 변경, 세션 만료·회수 및 서버 권한 검사를 구현했습니다. | [#18](https://github.com/dudco/sea-the-answer/pull/18) |
| 한국어 평가와 답변 표시 | 고정 근거 16개 사례와 평가 CLI를 추가했습니다. 문서 근거 표와 운항 차트를 연결하고, 입력량·응답 시간 제어와 저장 답변의 사람 검토 기능을 구현했습니다. 재로그인 직후 보고서 생성 오류도 수정했습니다. | [#20](https://github.com/dudco/sea-the-answer/pull/20) · [#22](https://github.com/dudco/sea-the-answer/pull/22) |
| 가상 항차와 선박 질의 | 인천–포트사이드 항차 시뮬레이터와 CSV·JSON 내보내기, 관리자 API 게시 도구를 만들었습니다. 선박 약칭, 지정 날짜 위치, 동일 대화의 선박·기간 조건 재사용을 구현했습니다. | [#26](https://github.com/dudco/sea-the-answer/pull/26) · [#32](https://github.com/dudco/sea-the-answer/pull/32) |
| 후속 계산과 시연 검증 | 같은 사용자의 동일 대화에서 완료된 계산 입력을 불러와 지정한 값만 바꾸도록 했습니다. 문서 목록 조회 뒤의 보고서 오분류를 수정하고, 인증 API로 6개 시나리오를 재현하며 도구 실행 실패를 구분하는 CLI를 추가했습니다. | [#36](https://github.com/dudco/sea-the-answer/pull/36) · [#39](https://github.com/dudco/sea-the-answer/pull/39) · [#46](https://github.com/dudco/sea-the-answer/pull/46) |
| 자동 검증 | GitHub Actions로 백엔드 테스트, 프런트엔드 테스트·빌드, 격리된 Docker 브라우저 통합 검증을 구성했습니다. | [#14](https://github.com/dudco/sea-the-answer/pull/14) |

## 대표 사례 — 문서 조회 뒤에도 이전 계산 이어가기

사용자가 연료를 100t에서 200t으로 바꾸고 문서 목록을 조회한 뒤 “아까 그 계산에서 거리만 1000nm로 바꾸면?”이라고 질문하면, 서버는 동일 대화의 완료된 계산 실행 기록을 불러옵니다. 명시한 거리만 갱신하고 연료·배출계수·재화중량은 유지합니다. 결과에 어떤 입력을 바꾸고 유지했는지, 어떤 계산을 이어받았는지도 기록합니다.

**2026년 12월 15일 팀 서버 인증 API 검증**

- 후속 계산 시나리오 **6/6** 통과. 연료 200t과 배출계수 3.114를 유지한 채 거리를 2,000해리에서 1,000해리로 바꾸면 CO₂는 **622.8t**, 참고 탄소집약도는 **10.38 → 20.76gCO₂/(DWT·nm)**로 반환됐습니다.
- 새 대화에서는 계산 조건을 다시 요청하고, 원래 대화로 돌아가 배출계수만 변경하면 기존 연료·거리 조건을 이어받는 것을 확인했습니다.
- 해답 2호의 **2026년 11월 9일 포트사이드 입항·정박**을 지정 날짜의 가상 기록에서 조회했습니다. 같은 질의의 비로그인 요청은 HTTP 401로 차단됐습니다.

[후속 계산 검증 CLI](https://github.com/dudco/sea-the-answer/blob/51c8e5b2413317a2845851e031b3ab1b2869a785/scripts/verify_calculation_context.py) · [후속 계산 회귀 수정 내역](https://github.com/dudco/sea-the-answer/pull/46)

## 시연 데이터와 팀 최종 평가

**개인 시연 데이터**를 위해 인천–포트사이드 가상 왕복 기록 **60건**을 재현했습니다. 이 중 귀항 32건에는 가상 예상 표시를 붙였습니다. 12월 15일 위치 검증에서는 이 시나리오에 저장된 과거 날짜를 조회했습니다. [왕복 시뮬레이터](https://github.com/dudco/sea-the-answer/blob/51c8e5b2413317a2845851e031b3ab1b2869a785/scripts/simulate_round_trip.py) · [시연 자료 게시 도구](https://github.com/dudco/sea-the-answer/blob/51c8e5b2413317a2845851e031b3ab1b2869a785/scripts/publish_simulated_voyage.py)

**팀 최종 평가**는 12월 16일 `51c8e5b`, Ollama `qwen3.6:35b` 환경에서 수행했습니다. 팀 최종보고서 8.2절 기준으로 17개 항목 중 **14개**가 합격했습니다. 일반 질의 20건의 **P95 3.05초**, 검색 **Recall@5 27/30**, 답변·출처 일치 **16/30**을 기록했습니다. 기능 분기 18/20, 답변·출처 일치 16/30, 한·영 질의 15/20은 각 합격 기준에 미달했습니다. [팀 평가 질의 세트](https://github.com/dudco/sea-the-answer/blob/4a625b45f4904ef589e7aea0d180087ceefe4410/scripts/fixtures/acceptance/README.md) · [평가 근거 확정 PR](https://github.com/dudco/sea-the-answer/pull/54)

## 검토할 코드와 문서

| 내용 | 링크 |
|---|---|
| 설치·실행·이용 | [팀 README](https://github.com/dudco/sea-the-answer#readme) · [사용자 안내](https://github.com/dudco/sea-the-answer/blob/51c8e5b2413317a2845851e031b3ab1b2869a785/docs/user-guide.md) |
| LLM·인증·표·차트 | [모델 공급자 명세](https://github.com/dudco/sea-the-answer/blob/51c8e5b2413317a2845851e031b3ab1b2869a785/docs/specs/llm-provider.md) · [인증 명세](https://github.com/dudco/sea-the-answer/blob/51c8e5b2413317a2845851e031b3ab1b2869a785/docs/specs/authentication.md) · [답변 표시 명세](https://github.com/dudco/sea-the-answer/blob/51c8e5b2413317a2845851e031b3ab1b2869a785/docs/specs/answer-presentation.md) |
| 한국어 근거 평가 | [평가 CLI](https://github.com/dudco/sea-the-answer/blob/51c8e5b2413317a2845851e031b3ab1b2869a785/scripts/evaluate_llm.py) · [고정 근거 사례](https://github.com/dudco/sea-the-answer/blob/51c8e5b2413317a2845851e031b3ab1b2869a785/scripts/fixtures/korean-llm-eval.json) · [사람 검토 CLI](https://github.com/dudco/sea-the-answer/blob/51c8e5b2413317a2845851e031b3ab1b2869a785/scripts/review_llm.py) |
| CI 및 개선 기록 | [후속 계산 수정 CI](https://github.com/dudco/sea-the-answer/actions/runs/48039324190) · [팀 변경 이력](https://github.com/dudco/sea-the-answer/blob/51c8e5b2413317a2845851e031b3ab1b2869a785/docs/changelog.md) |

*PR 및 프로젝트 상태 확인 · 2026년 12월 17일*
