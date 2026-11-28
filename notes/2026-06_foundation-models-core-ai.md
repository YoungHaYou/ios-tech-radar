# Foundation Models · Core AI

| 항목 | 내용 |
|---|---|
| 나온 때 | WWDC26 (2026.06) |
| 대상 | iOS 27 · macOS 27 · Xcode 27 (베타 당시 정보) |
| 상태 | 📘 정리 |

## 한 줄
앱 안의 AI 기능을 **Swift API 하나**로. 애플 온디바이스 모델·서버 모델·직접 가져온 모델을 같은 방식으로 부릅니다.

## 무엇이 바뀌었나
- **Foundation Models**: 온디바이스 모델이 이미지 입력을 받음. 서버 모델(Private Cloud Compute) 지원. 외부 제공자도 `LanguageModel` 프로토콜로 끼워 넣을 수 있음
- **Dynamic Profiles**: 스킬·하위 에이전트를 조합하는 API
- **Core AI** (신규): 내 모델을 기기에서 돌리는 프레임워크. Core AI 로 만든 언어 모델이 Foundation Models 에 그대로 꽂힘. Core AI·MLX 패키지는 오픈소스
- **Evaluations** (신규): 모델 응답 품질을 평가하는 프레임워크

## 실무에서 언제 쓰나
- 금융: 거래 내역 요약·분류, 고객센터 문장 다듬기 — 데이터가 기기 밖으로 안 나가는 점이 보안 심사에 유리
- 사내 모델이 있다면 Core AI 로 옮겨 Foundation Models 와 같은 코드로 호출
- 프롬프트를 바꿀 때 Evaluations 로 회귀 확인

## 주의할 점
- 온디바이스 모델은 기기·OS 조건이 있음. 미지원 기기 대체 흐름 필요
- 베타 기준 정보. 정식 문서로 API 이름 재확인

## 공부 순서
1. [Meet Core AI](https://developer.apple.com/videos/play/wwdc2026/324/)
2. [Integrate on-device AI models into your app using Core AI](https://developer.apple.com/videos/play/wwdc2026/326/)
3. [Bring an LLM provider to the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2026/339/)
4. 실습: 거래 메모 자동 분류 데모 (구조화 출력 + 미지원 기기 대체)

## 출처
- [Apple Newsroom — new intelligence frameworks and advanced tools (2026.06)](https://www.apple.com/newsroom/2026/06/apple-aids-app-development-with-new-intelligence-frameworks-and-advanced-tools/)
- [Platforms State of the Union — WWDC26](https://developer.apple.com/videos/play/wwdc2026/102/)
