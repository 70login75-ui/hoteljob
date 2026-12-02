# 호텔잡 (HOTEL JOB)

숙박업(호텔·모텔·펜션) 구인·구직 모바일 웹앱 V1.1

- 채용·인재: 채용공고(사장님) / 인재정보(구직자) 전환, 지역·직무 필터, 검색
- 인재정보: 인력 카드, 상세·연락처 보기, 관심 저장, Firebase `/hoteljob/seekers` 연동
- 글 올리기: 구인공고 / 구직 글 등록(자기소개·상세내용 포함)
- 커뮤니티: 사업자 / 종사자 게시판 분리, 글·댓글 작성, 본인 글 삭제
- 내 정보: Google 로그인, 내 공고·구직 글 마감/삭제, 관심 저장, Google Drive 백업(JSON) 내보내기·불러오기
- 데이터: Firebase Realtime Database `tonghap-calc` 의 `/hoteljob` 경로 + localStorage 폴백
- 배포: GitHub Pages, PWA(manifest + network-first service worker)

https://70login75-ui.github.io/hoteljob/
