# SwiftUI (iOS 27)

| 항목 | 내용 |
|---|---|
| 나온 때 | WWDC26 (2026.06) |
| 대상 | iOS 27 · Xcode 27 |
| 상태 | 📘 정리 |

## 한 줄
직접 짜던 것(그리드 재정렬, 스와이프, 툴바 넘침 처리)이 기본 API 로 들어오고, 빌드·상태 처리가 빨라졌습니다.

## 무엇이 바뀌었나
- **재정렬**: List 밖의 컨테이너(그리드 등)에서도 드래그 재정렬. 스와이프 액션을 아무 스크롤 뷰에
- **툴바**: `visibilityPriority`, `toolbarOverflowMenu`, `topBarPinnedTrailing` — 창이 줄어도 중요한 버튼 유지. 스크롤 시 내비게이션 바 접기
- **Document**: 비동기 읽기·쓰기, 진행률, 스냅샷 비교를 가진 새 Document 프로토콜
- **성능**: `@State` 가 매크로가 되어 지연 생성. `ViewBuilder` → `ContentBuilder` 로 빌드 시간 개선. `AsyncImage` 가 HTTP 캐시 사용
- **크기 조절**: iPad·iPhone 미러링에서 iOS 앱 창 크기 조절. 프리뷰에 크기 조절 핸들

## 실무에서 언제 쓰나
- 관심 종목 편집(그리드 재정렬)·계좌 목록 스와이프를 서드파티·UIKit 없이
- 버튼 많은 주문 화면 툴바를 화면 크기별로 정리
- `@State` 에 무거운 객체를 두던 곳의 불필요한 생성 제거

## 주의할 점
- iOS 27 이상 전용. 최소 지원 버전이 낮은 금융 앱은 `if #available` 분기 비용 고려
- 베타 1 에서 커스텀 내비게이션 전환 API 는 비어 있었음 (Apple Group Lab 답변)

## 공부 순서
1. [What's new in SwiftUI — WWDC26](https://developer.apple.com/videos/play/wwdc2026/269/)
2. [WWDC26 SwiftUI guide](https://developer.apple.com/wwdc26/guides/swiftui/)
3. 실습: 관심 종목 그리드 재정렬 + 스와이프 삭제 데모

## 출처
- [WWDC26 SwiftUI guide](https://developer.apple.com/wwdc26/guides/swiftui/)
- [WWDC26 iOS guide](https://developer.apple.com/wwdc26/guides/ios/)
