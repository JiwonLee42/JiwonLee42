# 안녕하세요, 백엔드 개발자 이지원입니다 👋

저는 팀과 함께 서비스를 기획부터 배포까지 끌고 가는 백엔드 개발자입니다.

성신여자대학교 컴퓨터공학과 졸업 (2026.08)<br>
성신여자대학교 융합보안공학과 부전공

[![Web Portfolio](https://img.shields.io/badge/🚀_Web_Portfolio-Visit_Site_→-FF4D4F?style=for-the-badge&logo=githubpages&logoColor=white)](https://jiwonlee42.github.io/portfolio_web/)
[![Tech Blog](https://img.shields.io/badge/📝_Tech_Blog-jiwon.log_→-1F8F5C?style=for-the-badge&logo=githubpages&logoColor=white)](https://jiwonlee42.github.io/dev-blog/)

[![Velog](https://img.shields.io/badge/Velog-20C997?style=for-the-badge&logo=velog&logoColor=white)](https://velog.io/@jayaione_ele)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ljw56b@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=notion&logoColor=white)](https://plump-nightshade-d81.notion.site/26aaf70e10a680b5a47fdfdbf2c65b2b?source=copy_link)

## 🛠 Tech Stack

### Backend

<div align="left">

<a href="https://www.oracle.com/java/">
<img src="https://img.shields.io/badge/Java-21-007396?style=for-the-badge&logo=openjdk&logoColor=white" />
</a>

<a href="https://kotlinlang.org/">
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" />
</a>

<a href="https://spring.io/projects/spring-boot">
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" />
</a>

<a href="https://www.postgresql.org/">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
</a>

<a href="https://www.mysql.com/">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
</a>

<a href="https://redis.io/">
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
</a>

</div>

### Infra

<div align="left">

<a href="https://aws.amazon.com/ec2/">
<img src="https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
</a>

<a href="https://www.docker.com/">
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</a>

<a href="https://kubernetes.io/">
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
</a>

<a href="https://www.terraform.io/">
<img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" />
</a>

</div>

## 💼 Experience

Backend Engineer Intern (2026.10 ~ 현재)
- 백엔드 서비스 신규 개발과 AWS 인프라 구성, 배포 자동화
- 운영 중인 서비스의 장애 원인 분석과 성능 개선

## 🚀 Projects

### [먹어도돼?](https://github.com/pp11t5/GERD_BE)
만성 위장 질환 식단 관리 앱, 데모 버전 3개월째 운영 중, 백엔드 기여도 100%
- Gemini 호출로 DB 연결이 묶이는 문제를 막기 위한 **트랜잭션 분리와 CircuitBreaker**
- 검색 서버 없이 오타까지 잡기 위한 **pg_trgm 자모 분해 검색**
- 성과: **외부 AI 호출 중 DB 연결 점유 최대 3초 → 0초**
- 📝 [한글 오타 보정: pg_trgm과 자모 분해](https://jiwonlee42.github.io/dev-blog/p/korean-typo-pg-trgm/) · [판정 조회와 저장의 트랜잭션 나누기](https://jiwonlee42.github.io/dev-blog/p/meal-record-transaction/) · [늦게 끝난 AI 분석이 최신 결과를 덮어쓰지 않게](https://jiwonlee42.github.io/dev-blog/p/symptom-analysis-version/)

### [NOOK](https://github.com/UMC-NOOK/Server)
독서 기록과 서재 관리 서비스, 백엔드 기여도 60%
- 조회마다 재계산하던 홈 통계를 없애기 위한 **Redis ZSET 캐싱**
- 배포 중 다운타임을 없애기 위한 **Terraform 기반 Blue/Green 무중단 배포**
- 성과: **홈 통계 API 최대 77% 단축(평균 18%, p95 20%), 배포 다운타임 0초**
- 📝 [월별 통계: 날짜 함수 제거와 Redis ZSet 캐싱](https://jiwonlee42.github.io/dev-blog/p/nook-monthly-stats/) · [블루그린 배포에서 만난 502](https://jiwonlee42.github.io/dev-blog/p/nook-blue-green-deploy/) · [dev에서 검증한 이미지를 그대로 운영으로](https://jiwonlee42.github.io/dev-blog/p/nook-cicd-pipeline/)

### [Linku](https://github.com/LinkYou-2025/LinkU_backend)
링크 관리 서비스, Google Play 출시, 인증과 세션 및 알림 담당, 백엔드 기여도 40%
- 전체 유저를 한 번에 읽던 배치를 바꾸기 위한 **Spring Batch 청크 처리와 키셋 페이징**
- 동시 로그인에도 기기 수 제한이 깨지지 않게 하는 **Redis Lua Script 원자 처리**
- 📝 [큐레이션 배치 스레드 풀 셀프 데드락](https://jiwonlee42.github.io/dev-blog/p/linku-batch-threadpool-deadlock/) · [링크 추천 OOM: HQL 파서가 터졌다](https://jiwonlee42.github.io/dev-blog/p/linku-recommend-oom/)

### [GAMO](https://github.com/GAMO-2025/gamo_2025) 🏆
가족 영상통화, 사진, 편지 공유 서비스, 영상통화와 STT 담당
- 동시 요청 시 통화 상태 꼬임을 막기 위한 **락 기반 통화 상태 머신 설계**
- 성과: **Made in SungShin 공모전 캡스톤디자인 부문 대상**
- 📝 [WebRTC 통화에서 서버는 신호만 나른다](https://jiwonlee42.github.io/dev-blog/p/gamo-webrtc-signaling/)

### [Let's Eat](https://github.com/PairMate/pairmate_backend)
마이크로서비스 기반 아동급식카드 플랫폼 (Spring Cloud, Kubernetes, Naver Cloud)

### [TAMINGO](https://github.com/TAMINGO-UMC/TAMINGO_BE)
시간과 이동 관리 iOS 서비스 백엔드 (Spring Boot, PostgreSQL, Redis)

## 🏅 Activities

- **UMC** 3기 · 8기 · 9기(파트장) · 10기(파트장)
- **9oormthon DEEP DIVE** 풀스택 수료
- **프로그라피 11기** BE 파트 수료

## 🏆 Awards

- 2026.02 성신여대 Made in SungShin 공모전 캡스톤디자인 부문 대상 (GAMO)
- 2025.02 구름톤 딥다이브 풀스택 과정 프로젝트 최종 우수상
- 2023.09 성신여대 컴퓨터공학과 소프트웨어 경진대회 은상
