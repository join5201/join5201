# 원인에 집착하는 개발자

"이게 왜 문제지? 근원은 어디지?"라는 질문으로 끝까지 파고드는 걸 좋아합니다.
복잡한 걸 단순하게 만드는 과정이 재밌어서 개발을 합니다.

---

## My Vision

**"복합적인 문제를 하나씩 쪼개어, 가장 단순한 해결책을 찾는 것"**

거대한 문제 앞에서도 당황하지 않고, 논리적인 단위로 분해해서
근본적인 해결책을 찾으려 합니다.

동작 원리를 이해하지 못한 채로 넘어가지 않으려고 합니다.
공식 문서와 소스코드를 직접 확인하는 것이 그 방법입니다.

---

## Project

### O2O 숙박 예약 서비스

1인 기획, 설계, 구현, 검증, 배포 | 2026.09 ~ 2026.11 | [저장소](https://github.com/join5201/stay-booking)

마지막 객실에 동시 예약이 와도, 같은 요청이 다시 와도 한 번만 처리되는 숙박 예약 서비스

Java 21, Spring Boot 4.1, Spring Data JPA, MySQL 8.4, Docker Compose, Nginx, AWS EC2, GitHub Actions, Grafana, Next.js 16

- 마지막 객실 동시 예약에 비관적 락 적용. 잠금 없이 동시 요청을 60회 시험하면 60회 전부 초과 판매, 적용 뒤 60회 모두 1건만 성공
- 검색에 캐시를 넣기 전에 부하 테스트로 병목 확인. 숙소 1,000개 데이터에서 검색 한 건의 쿼리를 5,201개에서 5개로, 동시 사용자 50명의 검색 p95를 9.97초에서 0.97초로 단축
- 구현과 검증을 분리한 AI 개발 워크플로우 운영. 구현 맥락을 모르는 평가 에이전트가 지적한 멱등키 판정 순서 결함을 코드에서 확인해 수정하고 회귀 테스트로 고정

이슈 110여 개와 PR 140여 개로 작업을 나눠 진행

## Tech Stack

### Backend

<img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white"> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white"> <img src="https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white"> <img src="https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white">

### Database & Infra

<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"> <img src="https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazon-ec2&logoColor=white"> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white"> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white"> <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white">

### Frontend

<img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black"> <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">

## Contact

[qseft5231@gmail.com](mailto:qseft5231@gmail.com) | [블로그](https://join5.tistory.com)
