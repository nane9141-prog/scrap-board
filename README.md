# 스크랩 보드

URL·캡션을 정리한 스크랩 카드 보드. 정적 페이지(`index.html` + `cards.json`).

- 최근순 정렬, 카테고리별 메인, 확인함 체크, 즐겨찾기
- 확인함·즐겨찾기는 브라우저 localStorage에 저장(백업·불러오기 지원)
- 카드 추가: `cards.json`에 항목 추가(id는 가장 큰 값 +1)

로컬 확인: `python -m http.server` 후 http://localhost:8000

카드에 `img`(대표 이미지 URL)를 넣으면 썸네일로 쓰고, 없으면 파비콘·첫 글자로 대체해요.
