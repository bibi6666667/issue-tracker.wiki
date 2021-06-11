## 현재까지 적용한 사항들
- ERD설계
- API 설계 및 Document 작성
- GitHub OAuth & JWT 토큰을 사용한 로그인
  - 현재 GitHub OAuth로 회원가입/로그인 후, GitHub 유저 정보를 가져오며, 로그인 유저에게 JWT토큰을 발급해 주는 상태
- AWS DB인스턴스, 서버 인스턴스 분리 생성
- 샘플 데이터를 반환하는 MockAPI 1차 배포 (+ 배포자동화, 슬랙 봇)
- Jasypt로 Client Secret, 데이터베이스 ID&PW 같은 민감정보 암호화
