💁‍♀️ 포스트맨 API Document : https://documenter.getpostman.com/view/15316683/TzY7cD5c

💁‍♀️ API 배포 서버 (현재 MockAPI 상태) : http://3.35.137.242:8080/

- 21.06.11 MockAPI 배포 완료
  - 제일 먼저 `/login`을 입력해 `jwt` 토큰 값을 받아야 함
  - 이후 요청 시 HTTP Header에 Key = `Authorization`, Value = `Bearer 토큰값`을 포함해야 함
  - GET 요청 시 샘플 데이터 리턴
  - POST, PUT, DELETE 요청 시 샘플 문자열 리턴

