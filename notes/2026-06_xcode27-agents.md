# Xcode 27 코딩 에이전트

| 항목 | 내용 |
|---|---|
| 나온 때 | WWDC26 (2026.06) |
| 대상 | Xcode 27 |
| 상태 | 📘 정리 |

## 한 줄
Xcode 안의 코딩 에이전트가 **테스트·Playground·프리뷰·시뮬레이터를 직접 돌려 스스로 검증**합니다.

## 무엇이 바뀌었나
- Anthropic·Google·OpenAI 에이전트를 Xcode 작업 흐름에서 사용
- 에이전트가 테스트 실행, Playground, 시뮬레이터 조작으로 결과를 확인 → 더 오래 혼자 작업
- 플러그인으로 사용자 스킬·MCP 도구·Agent Client Protocol 호환 에이전트 추가
- Plan Mode (먼저 계획을 세우고 승인 후 실행)
- 새 SwiftUI API 를 쓰도록 돕는 스킬이 기본 포함

## 실무에서 언제 쓰나
- 팀 규칙(아키텍처, 명명, 금지 API)을 스킬로 만들어 에이전트가 지키게
- 화면 명세·동시성 리뷰 같은 반복 검토를 MCP 도구로 연결 — [ios-agent-kit](https://github.com/YoungHaYou/ios-agent-kit) 와 같은 방향
- "테스트가 통과해야 끝" 을 에이전트 완료 조건으로

## 주의할 점
- 사내 코드가 외부 모델로 나가는지 보안 정책 먼저 확인
- 에이전트가 고친 코드도 리뷰는 사람이

## 공부 순서
1. [Inside Apple Intelligence and Xcode: Special Presentation](https://developer.apple.com/videos/play/wwdc2026/382/)
2. [Platforms State of the Union](https://developer.apple.com/videos/play/wwdc2026/102/)
3. 실습: ios-agent-kit 의 리뷰 규칙을 Xcode 스킬/MCP 도구로 옮겨 보기

## 출처
- [Apple Newsroom (2026.06)](https://www.apple.com/newsroom/2026/06/apple-aids-app-development-with-new-intelligence-frameworks-and-advanced-tools/)
