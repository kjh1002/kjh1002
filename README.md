# 👋 안녕하세요, 김준혁입니다

**"만든 서비스를 직접 배포하고, 운영하면서 끝까지 지키는 DevSecOps 엔지니어입니다."**

노드코퍼레이션에서 월세 카드 납부 서비스 **이지렌트**의 백엔드·인프라·보안을 맡고 있습니다. 기능을 만드는 데서 끝내지 않고, 그 기능이 운영 중에 어떻게 깨지고 어떻게 뚫릴 수 있는지까지 확인해서 막는 일을 좋아합니다.

- 🔭 **Focus:** 서비스 보안, 개인정보 보호, 배포·운영 자동화
- 🏢 **Now:** 노드코퍼레이션 Senior Manager · DevSecOps (2026.04 ~)
- 🎓 **School:** 서경대학교 소프트웨어학과 4학년

<br>

## 🚀 Key Achievements

### 🛡️ Security & Privacy
- **계정 탈취 경로 차단:** 소셜 계정 식별값만 보내면 검증 없이 로그인 토큰이 발급되던 공개 API를 없앴습니다. 같은 보안 점검에서 드러난 웹훅 위조, 인증번호 무차별 대입, 남의 계약 파일 열람 문제도 함께 막았습니다. [이지렌트]
- **암호화 키를 서버 밖으로:** 계좌번호 암호화를 AES-256-GCM으로 바꾸고, 마스터 키는 클라우드 HSM에만 두는 봉투 암호화로 옮겼습니다. 기존 데이터는 그대로 읽으면서 배치가 새 방식으로 다시 암호화합니다. [이지렌트]
- **기록이 남지 않으면 보여 주지 않기:** 관리자 화면의 개인정보는 가린 채로 두고 열람할 때마다 서버에 기록을 남깁니다. 기록에 실패하면 응답 자체를 막고, 탈퇴 회원 정보는 30일 보관 없이 바로 파기합니다. [이지렌트]
- **사진을 저장하지 않는 구조:** 아이 얼굴 가림은 교사 브라우저에서 끝내고 서버는 가린 사진을 제휴사로 바로 넘기게 설계해, 원본도 결과물도 서버에 남지 않습니다. [사진지킴이]

### ⚙️ Infra & Operations
- **배포 전송량 155MB → 0.9MB:** 배포할 때마다 jar를 통째로 두 노드에 보내 145초가 걸리던 것을, 라이브러리와 코드 계층을 나눠 평소에는 코드 0.9MB만 보내도록 바꿨습니다. [이지렌트]
- **실패한 배포가 서비스를 내리지 못하게:** 기동에 실패하면 이전 릴리스로 자동 복귀하고, 암호화 키 서비스에 닿지 않으면 기존 컨테이너를 내리기 전에 배포를 멈춥니다. 클라우드 DNS 갱신 지연으로 서버가 뜨지 못한 장애를 겪고 넣은 장치입니다. [이지렌트]
- **롤링 배포 7.5분 → 2.5분:** 연결 종료 대기 시간과 상태 확인 주기를 조정해 2개 노드 교체 시간을 줄였습니다. [사진지킴이]
- **첫 화면 이미지 6.2MB → 342KB:** 290px로 보이는 그림이 1254px PNG를 품고 있던 것을 WebP로 바꿔 95% 줄였습니다. [이지렌트]
- **코드로 만든 운영 환경:** 로드밸런서, 접속용 Bastion, 백엔드 2대, DB 2대를 Terraform으로 구성했습니다. [사진지킴이]

<br>

## 🛠 Tech Stack

**Languages**
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=Python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=TypeScript&logoColor=white)

**Backend & Frontend**
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=SpringBoot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=FastAPI&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=React&logoColor=61DAFB)

**Data**
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=MariaDB&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=PostgreSQL&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=Redis&logoColor=white)

**Infrastructure & DevOps**
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?style=flat-square&logo=Oracle&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=Cloudflare&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=Docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=Terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=GitHubActions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=Prometheus&logoColor=white)

<br>

## 📂 Projects

- **이지렌트(EasyRent)** — 월세를 카드로 결제하면 임대인 계좌로 송금해 주는 서비스. 2026년 6월부터 운영 중이며 백엔드·인프라·보안을 맡고 있습니다.
  [Backend](https://github.com/kjh1002/easyrent-backend) · [Frontend](https://github.com/kjh1002/easyrent-frontend) · [Admin](https://github.com/kjh1002/easyrent-admin)
- **우리반 사진지킴이** — 알림장 앱이 결제창처럼 불러 쓰는 아이 얼굴 가림 화면. 2026 제13회 SW 개발보안 경진대회 트랙 A 출품작으로, 2인 팀에서 백엔드·인프라·보안을 맡았습니다.
  [Backend](https://github.com/kjh1002/photo-guard-be) · [Frontend](https://github.com/kjh1002/photo-guard-fe) · [제휴사 데모](https://github.com/kjh1002/photo-guard-demo-host)

<sub>공개 레포는 비공개 원본에서 운영 주소·식별자·개인정보를 예시 값으로 바꾼 사본입니다.</sub>

<br>

## 📫 Contact
- **Email:** wnsgur39393@gmail.com
