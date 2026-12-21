# 김준혁 · DevSecOps

서비스를 만들고, 배포하고, 지키는 일을 합니다.
노드코퍼레이션에서 월세 납부 서비스의 백엔드·인프라·보안을 맡고 있고, 서경대학교 소프트웨어학과 4학년입니다.

| | |
|---|---|
| 소속 | 노드코퍼레이션 Senior Manager · DevSecOps (2026.04 ~) |
| 학교 | 서경대학교 소프트웨어학과 |
| 연락 | wnsgur39393@gmail.com |

![Java](https://img.shields.io/badge/Java_21-437291?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?style=flat-square&logo=oracle&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)

## 프로젝트

### 이지렌트(EasyRent) — 월세 카드 납부 서비스

`2026.06 ~ 운영 중` · 노드코퍼레이션 · 백엔드·인프라·보안 담당

월세를 카드로 결제하면 임대인 계좌로 송금해 주는 서비스입니다.

- **인증·접근 통제** — 보안 점검 지적 조치(토큰 발급 경로, 웹훅 검증, 무차별 대입, IDOR), 관리자 2차 인증과 권한 3단계
- **개인정보 보호** — 계좌번호 AES-256-GCM과 OCI KMS 봉투 암호화, 열람 감사 로그, 탈퇴 즉시 파기
- **배포·운영** — 2개 노드 배포와 자동 복귀, 배포 전 KMS 사전 점검, 지표·로그 수집과 운영 알림

[Backend](https://github.com/kjh1002/easyrent-backend) · [Frontend](https://github.com/kjh1002/easyrent-frontend) · [Admin](https://github.com/kjh1002/easyrent-admin)

### 우리반 사진지킴이 — 학급 사진 속 아이 얼굴 가림 게이트웨이

`2026.10` · 2026 제13회 SW 개발보안 경진대회 트랙 A 출품 · 2인 팀 · 백엔드·인프라·보안 담당

알림장 앱이 결제창처럼 불러 쓰는 가림 처리 화면입니다. 교사가 가린 사진만 제휴사 서버로 전달하고, 사진은 저장하지 않습니다.

- **게이트웨이** — FastAPI, 세션 원장, 서명 콜백과 SSRF 검사, 제휴사 API 키와 서버 IP 결합, 제휴사 SDK
- **인프라** — OCI Terraform(로드밸런서·Bastion·백엔드 2대·DB 2대), 롤링 배포
- **보안 점검** — 설계·코드 교차리뷰 13회 기록, 정적 분석·의존성 점검·SBOM을 묶은 점검 스크립트

[Backend](https://github.com/kjh1002/photo-guard-be) · [Frontend](https://github.com/kjh1002/photo-guard-fe) · [제휴사 데모](https://github.com/kjh1002/photo-guard-demo-host)

<sub>공개 레포는 비공개 원본에서 운영 주소·식별자·개인정보를 예시 값으로 바꾼 사본입니다.</sub>
