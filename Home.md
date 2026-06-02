# jarvis-gen-hud Wiki

> **아이언맨의 자비스를 진짜로 현실에 만들어보는 프로젝트.**
> 음성으로 대화하고, 작업 맥락에 맞는 UI(HUD)를 그 자리에서 생성해내는 엔지니어용 자비스.
> 부스트캠프 SNU 2026 · 프론트엔드 기말 프로젝트 (3주, 배포 가능한 개인 프로젝트)

## 이 위키에는
- **[[프로젝트 기획서]]** — 서비스 주제·핵심 기능 / 기술 스택 + 선택 이유 / 화면 흐름 초안
- **[[Agent Workflow]]** — 작업 쪼개기 기준 · AI 프롬프트 패턴 · 내가 검증할 체크포인트
- **[[회고 1주차]]** — 1주차 KPT 회고

## 한눈에
- **핵심(평가 대상):** LLM이 제약 JSX를 실시간 생성해 샌드박스에 렌더하는 **Generative HUD (React)**
- **위임 스택:** 두뇌=Hermes Agent(OpenAI 호환 API), 음성=faster-whisper+Qwen(로컬)+ElevenLabs, 라우팅=음성 로컬·화면 클라우드
- **배포:** 집 워크스테이션 서버 + 노트북 브라우저 접속 (포트포워딩+DDNS+Caddy)

## 주차별 목표
| 주차 | 목표 |
|---|---|
| 1주차 | 기획 완성 + Agent workflow 흐름 초안 ✅ |
| 2주차 | 앱 셸 + 스트리밍 대화 + generative HUD 코어 |
| 3주차 | HUD 발명 + 음성 파이프라인 + 배포·데모 |

## 링크
- 코드/README → [repo](https://github.com/boostcampwm-snu-2026-1/jarvis-gen-hud-minseok)
- 설계 배경 원문 → `jarvis_handoff.md` (repo)
- 2주 로드맵(M0–M6) → Cowork 라이브 아티팩트