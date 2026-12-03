# Cadence AI — AutoCAD 연동 sLLM 도면 검토 에이전트

> SK Networks Family AI Camp 23기 최종 프로젝트 (2026.3.26 ~ 5.20, 4인) · Backend / AI Agent / Infra · 기여도 30%
> 원본 팀 저장소: [SKN23-FINAL-2TEAM](https://github.com/SKNETWORKS-FAMILY-AICAMP/SKN23-FINAL-2TEAM) · 팀 README는 [README_TEAM.md](README_TEAM.md)

## 문제
설계 도면 검토는 법규·시방서·도면 객체를 함께 해석해야 해서 반복 수작업과 숙련자 의존도가 높다.

## 한 일
- **B2B 백엔드 API**: API Key 발급·관리, 조직별 라이선스·기기 인증, 사용량 조회
- **배관 검토 LangGraph 워크플로우**: 도면 파싱 → 기준 문서 검색 → 위반 판단 → 리포트 → 수정 제안. 연결 관계·이격 거리는 규칙으로 먼저 검출하고, 규정 해석만 RAG+LLM으로
- **하이브리드 검색**: BGE-M3 Dense + Sparse → RRF → Qwen3-Reranker, 도면 키워드 기반 멀티 쿼리
- **운영 추적**: Docker Compose 분리 구성, Langfuse로 요청·사용량·위반 유형 추적

## 검색 기법 비교 (개인 실험, 시방서 34,433청크 · 질의 300건)
| 기법 | R@5 |
|---|---|
| Dense | 0.317 |
| Hybrid RRF + Reranker | 0.333 |
| HyDE + Reranker | 0.283 (생성 문서가 "KS D 3504" 같은 고유 표기와 어긋나 실패) |
| Contextual Retrieval + Reranker | **0.693 (+118.6%)** |

## Stack
Python · FastAPI · LangGraph · vLLM · BGE-M3 · Qwen3-Reranker · PostgreSQL/pgvector · Redis · Langfuse · AWS · Docker Compose
