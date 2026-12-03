# 말로(MALLO) · 음성으로 주문하는 카페 키오스크

말로는 터치 화면으로 주문하기 어려운 고령층을 위한 Android 카페 키오스크입니다. 손님이 “아아 두 잔 주세요”라고 말하면 음성을 인식해 메뉴와 수량을 파악하고, 빠진 옵션은 음성으로 다시 묻습니다. 손님은 주문 내용을 들은 뒤 장바구니를 확인하거나 수량을 바꿀 수 있습니다.

## 팀 소개

한성대학교 모바일시스템응용프로젝트 7분반 6팀 **상어**입니다. 고령층이 익숙한 말로 카페 주문을 마칠 수 있도록 음성 인식, 주문 의도 해석, 음성 안내를 하나의 주문 화면에 연결했습니다.

| 팀장 | 팀원 |
| --- | --- |
| 김동환 | 민선홍, 성태영, 임주혁, 조윤경 |

## 구현과 시연

- [구현 브랜치 `board_stt_tts`](https://github.com/donghwnaa/cafe-kiosk-ai/tree/board_stt_tts)에서 Android 앱과 보드 연동 코드를 확인할 수 있습니다.
- [대화 검증 시나리오](https://github.com/donghwnaa/cafe-kiosk-ai/blob/board_stt_tts/docs/mallo-conversation-checks.md)에는 메뉴 추가, 옵션 확인, 수량 변경, 주문 취소를 시험할 때 쓸 발화와 예상 화면이 정리되어 있습니다.
- [오프라인 음성 인식 안내](https://github.com/donghwnaa/cafe-kiosk-ai/blob/board_stt_tts/docs/mallo-offline-stt.md)에서 보드의 음성 인식 설정을 확인할 수 있습니다.

## 개발문서

[기말 개발문서 6종 통합본 (PDF)](docs/mallo-development-docs.pdf)
