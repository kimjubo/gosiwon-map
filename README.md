# 전국 고시원 3D 지도

전국 고시원·고시텔을 3D 지도로 보는 페이지.

- `index.html`: 화면
- `gosiwon-korea.json`: 업소 자료
- `korea-map.json`: 시군구 경계
- `three.min.js`, `OrbitControls.js`: three.js r147 (MIT)

## 자료 한계

- 빠진 곳이 있다. 특히 경기.
- 전화번호 대부분은 검색 결과에서 모은 것이라 틀리거나 바뀐 번호가 있다. 전화로 확인하지 않았다.
- 업소마다 출처 링크가 있다.

## 출처

서울시 고시원 정보, 소방청 다중이용업소 목록, 상가정보, 인천소방본부·부평·계양·강서·서대문 고시원 현황, 웹 검색.
경계와 전화 일부: Overture Maps Foundation, © OpenStreetMap contributors.

## 카카오 실시간 옵션

기본은 꺼짐. 켜면 고른 시군구의 고시원을 카카오맵에서 그때 불러오고 저장하지 않는다.
`kakao-key.js`에 카카오 JavaScript 키를 넣어야 동작한다. REST API 키나 Admin 키는 넣지 말 것.
카카오 개발자 사이트에서 JavaScript SDK 도메인에 `https://kimjubo.github.io`를 등록하고 카카오맵 사용을 켜야 한다.
