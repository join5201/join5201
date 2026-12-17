# 원인에 집착하는 개발자

"이게 왜 문제지? 근원은 어디지?"라는 질문으로 끝까지 파고드는 걸 좋아합니다.
복잡한 걸 단순하게 만드는 과정이 재밌어서 개발을 합니다.

---

## My Vision

**"복합적인 문제를 하나씩 쪼개어, 가장 단순한 해결책을 찾는 것"**

동작 원리를 이해하지 못한 채로 넘어가지 않으려고 합니다.
공식 문서와 소스코드를 직접 확인하는 것이 그 방법입니다.

---

## Project

### [O2O 숙박 예약 서비스](https://github.com/join5201/stay-booking)

마지막 객실에 동시 예약이 와도, 같은 요청이 다시 와도 한 번만 처리되는 숙박 예약 서비스. 기획부터 배포까지 혼자 진행했습니다. (2026.09 ~ 2026.11)

- 마지막 객실 동시 예약을 비관적 락으로 처리하고 동시 요청 시험으로 한 건만 성공함을 확인
- 검색에 캐시를 넣기 전에 원인부터 찾아 숙소 수만큼 늘던 쿼리를 고정 개수로 묶음
- 구현 맥락을 모르는 AI 평가 에이전트로 검증해 멱등 처리 순서 결함을 찾아 수정

## Tech Stack

### Backend

<img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white"> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white"> <img src="https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white"> <img src="https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white">

### Database & Infra

<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"> <img src="https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazon-ec2&logoColor=white"> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white"> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white"> <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white"> <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white"> <img src="https://img.shields.io/badge/Loki-F46800?style=for-the-badge&logo=grafana&logoColor=white"> <img src="https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white">

### Frontend

<img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black"> <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">

## Contact

<a href="mailto:qseft5231@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"></a> <a href="https://join5.tistory.com"><img src="https://img.shields.io/badge/Tistory-000000?style=for-the-badge&logo=tistory&logoColor=white"></a>
