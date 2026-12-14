# kr-app

국내장 자동매매([kr-daily-runner], 비공개)를 휴대폰에서 보고 승인하는 화면입니다.
이 저장소에는 화면 코드만 있고 매매 데이터는 없습니다. 데이터는 휴대폰에 저장한 GitHub 토큰으로 비공개 저장소의 `state` 브랜치에서 읽어옵니다.

- 오늘 후보: 장 상황, 후보 종목(진입·손절·목표), 리스크 점검, 종목 골라 승인 / 오늘은 패스
- 보유 종목: 장중 10분마다 갱신되는 보유 종목과 손절·목표가
- 주문 기록: 아침 주문 결과
- `?demo=1`: 예시 데이터로 미리 보기

토큰: GitHub → Settings → Developer settings → Fine-grained tokens → 저장소 `kr-daily-runner`만, Repository permissions → Contents: Read and write.
