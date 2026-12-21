# 👋 안녕하세요, 김준혁입니다

**"만든 서비스를 직접 배포하고, 운영하면서 끝까지 지키는 소프트웨어 개발자입니다."**

노드코퍼레이션과 프리랜서 계약을 맺고 월세 카드 납부 서비스 **이지렌트**의 백엔드·인프라·보안을 맡고 있습니다. 기능을 만들고 나면 운영 중에 어디서 깨지고 어떻게 뚫릴 수 있는지 확인해서 막아 둡니다.

- 🔭 **Focus:** 서비스 보안, 개인정보 보호, 배포·운영 자동화
- 🏢 **Now:** 노드코퍼레이션 프리랜서 개발자 (이지렌트 백엔드·운영)
- 🎓 **School:** 서경대학교 소프트웨어학과 4학년

<br>

## 🚀 Key Achievements

### 🛡️ Security & Privacy
- **검증 없는 로그인 API 폐지:** 소셜 계정 식별값만 보내면 로그인 토큰을 내주는 공개 API가 있어서, 식별값을 아는 사람은 남의 계정으로 들어갈 수 있었습니다. 이 API를 없앴고, 같은 점검에서 나온 웹훅 위조, 인증번호 무차별 대입, 남의 계약 파일 열람도 막았습니다. [이지렌트]
- **계좌번호 암호화 키 분리:** 계좌번호를 AES-256-GCM으로 암호화하고 마스터 키는 클라우드 HSM에만 둡니다. 예전 방식으로 저장된 데이터는 그대로 읽히고, 배치가 차례로 새 방식으로 다시 암호화합니다. [이지렌트]
- **개인정보 열람 기록:** 관리자 화면은 개인정보를 가려서 보여 주고, 열람할 때마다 서버에 기록합니다. 기록에 실패하면 내용을 내려보내지 않습니다. 탈퇴한 회원의 정보는 30일 보관하던 것을 바로 파기하도록 바꿨습니다. [이지렌트]
- **사진을 저장하지 않는 서버:** 아이 얼굴은 교사 브라우저에서 가리고, 서버는 가린 사진을 제휴사로 넘기기만 합니다. 원본과 결과물 모두 서버에 남지 않습니다. [사진지킴이]
- **출석 인증번호 검증:** 대리 출석을 막으려고 인증번호 유효 시간을 2~3분으로 줄였습니다. 서버는 오늘 등록된 차시인지, 휴강은 아닌지 확인한 뒤에만 번호를 발급합니다. [부트캠프 LMS]

### ⚙️ Infra & Operations
- **배포 전송량 155MB → 0.9MB:** 배포할 때마다 155MB짜리 jar를 두 노드에 통째로 보내느라 145초가 걸렸습니다. 라이브러리와 코드를 계층으로 나눠서, 라이브러리가 바뀌지 않으면 코드 0.9MB만 보냅니다. [이지렌트]
- **배포 실패 시 자동 복귀:** 새 버전이 기동에 실패하면 이전 릴리스로 돌아갑니다. 암호화 키 서비스에 연결되지 않으면 기존 컨테이너를 내리기 전에 배포를 멈춥니다. 클라우드 DNS 갱신이 늦어 서버가 뜨지 못한 장애를 겪은 뒤에 넣었습니다. [이지렌트]
- **롤링 배포 7.5분 → 2.5분:** 연결 종료 대기 시간과 상태 확인 주기를 조정해 노드 2대를 교체하는 시간을 줄였습니다. [사진지킴이]
- **첫 화면 이미지 6.2MB → 342KB:** 290px로 표시되는 그림 9개가 1254px PNG를 담고 있어서 WebP로 바꿨습니다. [이지렌트]
- **DB 비밀번호 교체로 생긴 장애 복구:** 관리형 DB는 비밀번호를 7일마다 바꾸는데 서버는 시작할 때만 읽어서, 9일 넘게 DB 인증에 실패했습니다. 상태 확인에 DB 연결을 넣어 교체 뒤에는 서버가 다시 뜨도록 고쳤고, 그동안 쌓인 수집 작업 261건을 다시 처리했습니다. [품록]
- **Terraform으로 만든 운영 환경:** 로드밸런서, 접속용 Bastion, 백엔드 2대, DB 2대를 Terraform 코드로 구성했습니다. [사진지킴이]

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

### 🏢 프리랜서 (노드코퍼레이션)

**제때(ZETTE) · 이지렌트(EasyRent)** · `2026.04 ~ 운영 중`<br>
월세를 카드로 결제하면 임대인 계좌로 송금해 주는 서비스입니다. 같은 기능을 이름과 운영사가 다른 두 서비스로 운영하고 있어서, 이지렌트에서 먼저 고친 뒤 제때에 옮깁니다. 두 서비스의 백엔드·인프라·보안과 관리자 콘솔을 맡고 있습니다.<br>
이지렌트: [Backend](https://github.com/kjh1002/easyrent-backend) · [Frontend](https://github.com/kjh1002/easyrent-frontend) · [Admin](https://github.com/kjh1002/easyrent-admin) / 제때: 🔒 비공개

**홈옵션(HomeOption)** · `2026.08 ~ 2026.09` · 🔒 비공개<br>
분양받은 집을 실사 3D로 둘러보며 옵션을 고르고 카드로 결제하는 서비스입니다. 주문·결제 서버를 새로 만들고, Cloudflare Pages Functions에 있던 주문 API를 이 서버로 옮겼습니다.

### 🎓 공모전 · 교내

**우리반 사진지킴이** · `2026.10`<br>
알림장 앱이 결제창처럼 불러 쓰는 아이 얼굴 가림 화면입니다. 2026 제13회 SW 개발보안 경진대회 트랙 A에 2인 팀으로 출품했고, 백엔드·인프라·보안을 맡았습니다.<br>
[Backend](https://github.com/kjh1002/photo-guard-be) · [Frontend](https://github.com/kjh1002/photo-guard-fe) · [제휴사 데모](https://github.com/kjh1002/photo-guard-demo-host)

**품록(PUMLOG)** · `2026.08 ~ 2026.12` · 🔒 비공개<br>
산 물건의 영수증, 보증 기한, 중고 시세를 제품 카드 하나로 관리하는 서비스로, 기획부터 배포까지 혼자 개발했습니다(코드 작성은 2026년 11월부터). 영수증 사진을 올리면 AI가 읽어 제품 카드를 만들고, 중고 거래 사이트 시세를 사흘마다 모읍니다. 서비스 코드와 AWS 운영 환경(Terraform)을 만들어 실제 도메인으로 배포했습니다.

**OpenCheckup** · `2026.08` · 🔒 비공개<br>
GitHub 저장소 주소를 넣으면 국내 표준(TTA) 형식의 SBOM을 만들고 취약점을 진단합니다. 저장소에 선언된 인프라 구성을 읽어 위험한 요청 흐름도 그림으로 보여 줍니다. 2026 ICT 표준 챌린지 공모전 출품작입니다.

**서경대 청년도약 부트캠프 웹사이트 · LMS** · `2026.07 ~ 2026.11` · 🔒 비공개<br>
부트캠프 소개 사이트와, 수강신청부터 출석·이수 판정까지 처리하는 LMS입니다. 팀으로 만들어 학교 서버에서 운영했고, 저는 화면 개발과 배포를 주로 맡았습니다. 학교 서버가 내부망이라 자동 배포가 닿지 않아서 이미지를 직접 빌드해 올렸습니다.

### 🧪 개인

**toss-trader** · `2026.09` · 🔒 비공개<br>
증권사 Open API로 주식을 자동 매매하는 봇과 운영 대시보드입니다. 시세 수집, 전략, 위험 관리, 백테스트를 갖췄고 기본은 모의 체결입니다. 실주문은 환경 변수 설정, 모드 전환, 시간 제한이 있는 활성화를 모두 거쳐야 나가며 재시작하면 꺼집니다.

<sub>공개 레포는 비공개 원본에서 운영 주소·식별자·개인정보를 예시 값으로 바꾼 사본입니다.</sub>

<br>

## 📫 Contact
- **Email:** wnsgur39393@gmail.com
