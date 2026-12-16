# Changelog

### Fixed — 조문·가지번호 상한 재측정 (Unreleased)

- `data/statute_bounds.json`, `data/statute_subarticles.json` → version 2026.10. law.go.kr 현행 본문(부칙 제외, 삭제·시행 예정 조문 포함)에서 2026-10-21 재측정했다. 가지번호 상한이 28개 중 27개에서 실제보다 낮아, 저작권법 제35조의5(공정이용)·제101조의4, 민법 제959조의20, 형사소송법 제220조의2 같은 실존 조문을 "가지번호 날조"로 FAIL 처리했다. 조문 상한도 10개가 틀렸다. 도로교통법(205→166)·의료법(95→93)·특정금융정보법(22→20)·신용정보법(53→52)은 상한이 높아 없는 조문이 통과했고, 정보통신망법(76→77)·전자문서법(37→46) 등은 실존 조문을 막았다.
- 내장 fallback 값도 같은 수치로 맞췄다. 회귀 테스트 11건을 추가했다.
- `legal-case-search/references/amendments-checked-2026-10.md`: 정보통신망법 제44조의6(2026. 1. 6. 개정, 분쟁조정부), 저작권법 제101조의4, 형사소송법 제220조의2(2027. 8. 5. 시행) 색인.

### Fixed — 준사법기관 결정례 인용 검증 (Unreleased)

- `verify_legal_factuality.py`: 조세심판원(`조심 2023서1234`, 구 `국심`)과 노동위원회(`중앙2023부해1234` 등) 결정번호를 별도 패턴으로 인식해 `cited_tribunal_decisions`에 분리. 이전에는 조세심판 번호를 "비표준 사건부호"로 오탐하고, 노동위 번호는 검출하지 못해 미래 연도 날조도 통과했다.
- `legal-case-search`: 조세심판·노동위·행정심판 조회 도구(`execute_tool` 경유) 라우팅 표 추가.
- `korean-doc-parser`: 신구대조표·서식 채우기·HWPX 생성은 `kordoc` MCP(`compare_documents`·`fill_form`·`generate_document`)로 보내도록 명시.

### Added — hypercore 아이디어 12·15·16 반영 (출처 라벨, 수정 sweep, 답만 보고 틀)

- `scripts/certify_evidence_file.py`: `--source-label live|api|rendered|snapshot|reader` 옵션과 기록 필드 `source_label`. 미지정이면 필드가 생기지 않는다. `skills/web-evidence-capture`에 라벨표 절 추가.
- `scripts/check_revision_residue.py`(신규)와 `tests/test_check_revision_residue.py`: 수정 요청 반영 후 옛 값 잔존을 공백 무시로 찾고, 사유 없는 잔존은 exit 1. `skills/legal-draft-builder`에 변경 지도·잔존 sweep 절(본문/표/별지/증거 목록/번호/사본) 추가.
- `skills/sqlite-evidence-query`: 답만 쓰는 보고 틀과 종료 상태 4종 추가.
- `NOTICE`: hypercore(MIT) 출처 표기.

### Removed — 미사용 스킬·매니페스트 전용 MCP 및 korean_law_proxy 정리 (0.5.2)

- `skills/convert-documents-to-markdown`: `korean-doc-parser` 및 `kordoc`과 기능이 중복되는 외부 안내 전용 스킬 삭제.
- `skills/developer-resources`: 정적 데이터셋 의존 스킬 및 관련 스크립트(`scripts/query_dev_resources.py`), 단위 테스트(`tests/test_query_dev_resources.py`) 삭제.
- `mcp/grep_app`, `mcp/xds`: 실제 서버 패키지가 없는 매니페스트 전용 스펙 디렉터리 삭제, `plugin.json` 및 `package.json` 키워드 정리.
- `korean_law_proxy`: `mcp_config.json` 프록시 항목 및 래퍼(`scripts/korean_law_mcp_wrapper.mjs`) 제거. `legal-case-search` 스킬은 `lazyforensic_korean_law`(실시간 API)와 `lazyantigravity_korean_law_offline`(오프라인 랜드마크 DB)을 직접 호출하도록 경로 재설정.

### Changed — Claude Opus/Sonnet 5.5 및 Gemini 3.8 Flash 세션 모델 연동 대응 (0.5.1)

- `plugin.json`: Gemini 3.8 Flash 외 Claude Opus 5.5 / Sonnet 5.5 세션 모델 지원 명시 및 버전 패치 갱신 (0.5.1).
- `package.json`: 버전 0.5.1. `npm test`는 `scripts/run_tests.mjs`가 repo `.venv` python을 먼저 찾아 pytest를 돌린다(Windows `.venv/Scripts/python.exe` 포함). 시스템 python에 `olefile`이 없어 1건 실패하던 문제 해소.
- `skills/humanize-korean`: 서브에이전트 모델 힌트에 Claude 5.5 세션 `inherit` 및 Gemini 세션 `pro` 가이드 반영.

### Changed — Gemini 3.8 Flash session default

- `plugin.json` description and longDescription name Google Antigravity + Gemini 3.8 Flash as the session default.

### Fixed — Humanize SKILL_ROOT, hook matchers, Guard Pack sync, High-Fidelity branding

- `scripts/resolve_plugin_root.py`: Antigravity `${PLUGIN_ROOT}` / `plugin.json` walk-up. Stops at a real plugin root; never returns `C:\`.
- `hooks.json` PostToolUse matchers include `write_file`/`WriteToFile`/`Bash`/`Shell`.
- Guard Pack files resynced from canonical lazyforensic (`markdown_structure_guard`, `stop_claim_guard`, `coverage_audit`).
- `--high-fidelity` help and docs describe a local evidence-tag/morpheme gate. No Vertex API call.

### Added — Section 5.1 #3 한국사 사건/조약/학술논문 날조 차단 & Section 5.1 #4 불가능한 사법절차 차단 & Section 7-8 팩트체크 헬스체크 (100점 감사)

- `scripts/verify_legal_factuality.py`:
  * **Section 5.1 #3 한국사 사건 및 조약 날조 차단**: 한자 숫자(`四`, `五`, `二` 등) 및 한자 접두사(`第`), 한자 사건명(`甲午改革`, `乙巳條約`, `東學農民`, `壬辰倭亂` 등) 지원 및 단일 발생 사건/개혁(`을미개혁`, `을미사변`, `한일병합조약`, `조미수호통상조약`, `한일기본조약`, `남북기본합의서`, `4·19 혁명`, `5·18 민주화운동`, `6월 민주항쟁`) 2차 이상 차수 날조 전수 차단.
  * **Section 5.1 #3 학술 논문 및 저널 인용 날조 차단**: 실존하지 않는 가짜 학술지/논문집(`대한인공지능법학회지`, `한국사이버포렌식학회논문집`, `한국디지털증거법학회지` 등) 및 미래 연도(> 2026년) 학술 논문 인용 날조를 기계적으로 차단.
  * **Section 5.1 #4 불가능한 사법 절차 날조 차단**: 대한민국 실정법(형사소송법 제448조, 제246조, 헌법 제12조, 제111조 등)상 성립할 수 없는 사법 절차(`대검찰청의 약식명령 청구`, `고등검찰청의 약식기소`, `경찰의 영장 직접 청구`, `경찰의 직접 기소/공소제기`, `헌법재판소의 징역형 선고`, `민사소송에서의 징역형 선고`, `형사소송의 원고` 등)를 문장 내 장문 복문 수식어(25자 이상)와 상관없이 탐지하며, 상급 검찰청의 합법적인 수사 지휘/검토 지시 문맥은 허용하도록 음성 룩어헤드 완비.
  * **Section 7-8 종합 헬스체크 CLI (`--health-check`)**: 법령 조문, 판례 연도, 법원 명칭, 관공서 및 학술지 명칭, 역사적 사건(한자 차수 포함), 사법 절차(장문 복문 포함), Evidence-First 프로토콜 전수 10대 카테고리 기계적 테스트 및 100점 만점 판정 시스템 신설.
- `skills/legal-draft-builder/SKILL.md`: Section 5.1 #3 & #4 방어 프로토콜 및 `--health-check` 명령어 가이드, 트리거 동기화 추가.
- `tests/test_verify_legal_factuality.py`: 역사 사건 날조 차단, 한자 차수/단일 사건 차단, 사법 절차 날조 차단(장문 복문), 학술 인용 날조 차단, 종합 헬스체크 100점 검증 테스트 추가 (총 32개 전수 통과).

### Added — Section 5.1 #2 공공기관 및 폐지 부처 명칭 날조 차단 & Section 6 Legal Claim Ledger 프로토콜

- `scripts/verify_legal_factuality.py`: 가짜 법원 명칭(`FABRICATED_COURT_RE`, e.g. 서울민사지방법원, 한국연방법원 등) 및 가짜 공공기관/위원회(`FABRICATED_AGENCY_RE`, e.g. 사이버수사처, 디지털포렌식청, 개인정보보호청 등)를 한국어 조사/접미사(`와`, `과`, `도`, `만`, `은`, `는`, `이`, `가` 등) 전수 결합 경계로 완벽 탐지. 폐지된 25개 구 정부 부처명(`ABOLISHED_GOV_AGENCIES`)의 현행 승계 부처 병기 시 경고 처리 및 `--allow-historical` 플래그 지원. `verify_legal_text`에 `claim_ledger_path` 연동 직접 지원.
- `scripts/verify_claim_ledger.py`: Section 6 Legal Claim Ledger 프로토콜 검증기 신설 — 2개 이상의 독립 도메인(IPv4 직접 지원) 또는 2개 이상의 독립 법령/판례 출처(민법·형법뿐만 아니라 근로기준법, 저작권법, 특허법, 자본시장법 등 26대 법률 전수 지원), 서문/메타데이터 테이블 선행 마크다운 문서 파싱 강건화, 명시적 반증 검색(Counter-Search) / 반대 법리 검증, 1차 출처 명시, 소장/준비서면 인용 잠금(`[Claim X]`는 `VERIFIED` 상태만 인용 허용) 검증.
- `scripts/generate_legal_draft.py`: `--claim-ledger` CLI 옵션 및 `generate()` 파라미터 신설, 문자열 사실관계 목록 입력 호환성 확장.
- `scripts/legal_factuality_guard.mjs`: `claim-ledger.md` / `claim_ledger.md` 자동 탐지 시 `--claim-ledger` 연동 검증 자동 실행.
- `scripts/verify_legal_factuality.py --claim-ledger <path>`: 법률 문서 초안 검증 시 Claim Ledger 연계 검증 지원.
- 단위 테스트 신설 및 보강: `tests/test_verify_legal_claim_ledger.py` 신설(9개), `tests/test_verify_legal_factuality.py`에 날조 법원/기관 조사 결합, 역사적 부처 병기, 소장 생성기 원장 연동 테스트 추가.

### Added — Guard Pack 도입 (GUARD_PACK_VERSION 1.0.0, canonical: lazyforensic)

- `hooks.json` 신설 + `plugin.json`에 `hooks` 필드 등록 — 이 플러그인은 지금까지 훅 방어선이 전무했다.
- **markdown_structure_guard.mjs** (`scripts/`): 문서 쓰기 직후 생성 파이프라인 스트리핑(빈 링크 `[](`, 빈 불릿 `-  : `, 빈 강조, 고아 `$수식`, 미닫힘 코드펜스, 표 열 불일치)을 탐지한다. PostToolUse(문서 쓰기 + bash 리다이렉트)에 FAIL_CLOSED 배선. `--check <path…>` 일괄 검사 모드 포함.
- **coverage_audit.mjs** (`scripts/`, synced from canonical): 원문 대조 커버리지 감사 도구. `--source` 원문 파일 없이는 실행을 거부해 순환 감사를 구조적으로 차단하고, 항목별 원문 행 → 산출 위치 매핑 수신증을 남긴다.
- **stop_claim_guard.mjs** (`scripts/`): Stop/SubagentStop 에서 최종 메시지가 완료 선언(완료/전수/100%/모두 통과)인데 반증 가능한 증거(실행 명령, 테스트 수, 산출물 경로, 커밋 SHA)가 없으면 `{"decision":"block"}`으로 증거 첨부를 요구한다. `stop_hook_active` 존중(무한 루프 없음), 페이로드 판독 불가 시 no-op, 절대 non-zero로 빠지지 않는다.
- 배선 정책: 타 플러그인과 동일한 FAIL_CLOSED 원칙(문서 쓰기 가드) + Stop 가드는 정책 미기재(스크립트가 자체적으로 항상 exit 0). 훅 페이로드 규약은 lazyforensic/hallucination_guard와 Antigravity codex-hook 계약을 따른다.
