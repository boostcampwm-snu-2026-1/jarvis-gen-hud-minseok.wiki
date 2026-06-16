# jarvis-gen-hud Wiki

> 아이언맨의 자비스를 현실에 만드는 React 프론트엔드 프로젝트.
> 핵심 평가 대상은 작업 맥락에 맞는 UI를 실시간 생성하는 **Generative HUD**다.

## Core Docs
- **[[프로젝트 기획서]]** — 서비스 주제, 핵심 기능, 기술 스택, 화면 흐름
- **[[Jarvis Handoff|Jarvis-Handoff]]** — 설계 배경과 핵심 의사결정 맥락
- **[[Agent Workflow]]** — 에이전트 작업 단위, 프롬프트 패턴, 검증 체크포인트
- **[[Tasks]]** — 로드맵 기반 task/issue 정리
- **[[Design System|Design-System]]** — Generative HUD가 사용할 디자인 토큰과 허용 프리미티브
- **[[M0 Runbook|M0-Runbook]]** — de-risk spike 실행/검증 기록
- **[[회고 1주차]]** — 1주차 KPT 회고
- **[[회고 2주차]]** — 2주차 KPT 회고
- **[[회고 3주차]]** — 3주차 KPT 회고

## Build Briefs
- **[[M1 App Shell|Brief-M1-App-Shell]]** — React 앱 셸 + Hermes SSE 스트리밍
- **[[M2 Design System|Brief-M2-Design-System]]** — HUD 토큰 + 프리미티브 + gallery
- **[[M3 Generative HUD|Brief-M3-Generative-HUD]]** — 제약 JSX 생성, 샌드박스, 자기치유
- **[[M4 HUD Invention|Brief-M4-HUD-Invention]]** — 본 적 없는 작업의 HUD 발명 (envelope, label-only 거부)
- **[[M4b Session Continuity|Brief-M4b-Session-Continuity]]** — 세션 연속성 (/v1/responses 전환·대화 영속)
- **[[M4c Single Self|Brief-M4c-Single-Self]]** — 단일 자아 (단일 envelope 턴 스트리밍)
- **[[M5 Hybrid Voice Routing|Brief-M5-Hybrid-Voice-Routing]]** — 로컬 음성 즉답 + HUD 병렬 라우팅
- **[[M5a Live HUD Orchestrator|Brief-M5a-Live-HUD-Orchestrator]]** — 라이브 HUD 채널 (오케스트레이터·WS 푸시)

## Decisions
- **[[ADR 0001 Framework Hermes|ADR-0001-Framework-Hermes]]**
- **[[ADR 0002 Hermes Feasibility|ADR-0002-Hermes-Feasibility]]**
- **[[ADR 0003 Hermes Config Changes|ADR-0003-Hermes-Config-Changes]]**
- **[[ADR 0005 Dynamic Live Sources|ADR-0005-Dynamic-Live-Sources]]**

## Current Shape
- **0부터 짓는 범위:** Generative HUD
- **두뇌:** Hermes Agent의 OpenAI 호환 `/v1/responses`
- **프론트:** React + Vite + TypeScript
- **HUD 원칙:** LLM은 orchestration, 수치/계산은 deterministic 코드/도구
- **보안 원칙:** API key는 프론트/커밋에 노출하지 않고, dev Vite/Caddy 프록시가 서버 측에서 주입
