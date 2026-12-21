# 👋 Hello, I'm handssu!

## 🎓 About Me

- 🏫 Sungshin Women's University / Department of Convergence Security Engineering
- 💻 System Security
- 🔐 System Security, Cloud Security
- 🚀 Currently Learning Linux

## 🎯 My Goal

> I want to live while protecting people’s information.

---
## 🦖 Main Projects

### 컨테이너 취약점 영향 평가 · MobiSec 2026

**제1저자 · 연구 설계, 실험 환경 구축, 결과 분석, 영어 포스터 발표**

Caddy, Traefik, Prometheus의 취약점 6건을 대상으로 애플리케이션 소스 코드 제공 여부에 따라 LLM의 판단이 어떻게 달라지는지 비교했습니다.

| 제공 자료 | 판단 보류 / 유효 응답 | 판단 보류율 |
| --- | ---: | ---: |
| 이미지에서 추출한 자료 | 13 / 28 | 46.4% |
| 애플리케이션 소스 코드와 문서 | 3 / 30 | 10.0% |

총 60회 중 인용 검증을 통과한 58회를 분석했습니다. 소스 코드를 제공하면 판단 보류율이 낮아졌지만, 같은 결론을 반복한 경우에도 근거는 달라졌습니다. 실제 영향이 확인된 사례는 포함되지 않아 탐지 정확도에 대한 결론은 유보했습니다.

### 웹 공격 탐지와 오분류 분석 · 한이음 드림업 2026

**팀장 · SecureBERT 2.0 파인튜닝, 오분류 분석, 협업 관리 · 공모전 장려상**

발표용 오탐률 계산에서 한글 요청이 빠진 것을 발견해 팀에 공유했습니다. 로컬 서버에 요청 3,870건을 보내 AI 단독 판정과 서버의 최종 판정을 비교했습니다.

- 한글 정상 요청 270건의 오탐률은 96.67%에서 28.89%로 낮아졌습니다.
- 특정 인코딩이 적용된 공격 600건의 재현율도 67.00%에서 62.33%로 낮아졌습니다.
- 공격을 정상으로 잘못 바꾼 37건 중 28건이 이 집단에 집중돼, 팀에 해당 유형의 판정 기준 검토를 제안했습니다.

### 웹 CTF 문제 개발과 배포 · 2025–2026

세 대회에서 웹 문제 5개를 출제했습니다. 모든 문제를 직접 기획 및 개발했으며 Docker Compose로 실행 환경을 구성하고 드림핵에 파일을 올린 뒤 버그를 수정했습니다.

| 대회 | 출제 문제 | 활용 기술 |
| --- | --- | --- |
| SEGment CTF | Global Search, Back Office | Flask, Node.js, Docker Compose |
| KoS CTF · 웹 부문 팀장 | dinorunner, 산중호걸(?) | Express, Flask, Docker Compose |
| 융보공 CTF | 안놔의 일상 | Flask, SQLite |

## 📙 제1저자 학술 발표

- **MobiSec 2026** · LLM-Based Container Vulnerability Assessment With and Without Application Source Code: A Case Study
- **CISC-S’26** · PQC 전환 환경에서 TLS 1.3 동적 리키잉(Rekeying)의 구조적 한계와 개선 방안

## 🛠️ Tech Stack

<!-- 필요한 기술만 남기고 추가/삭제하세요. -->

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white)
<!-- ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) -->
<!-- ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) -->
![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
<!-- ![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=Android&logoColor=white) -->

---

## 📫 Contact

📧 Email: 20240951@sungshin.ac.kr

🔗 GitHub: [github.com/handssu](https://github.com/handssu)

💻 Portfolio: [handssu.github.io](https://handssu.github.io)

---

⭐ Thanks for visiting my profile!

<!--
**handssu/handssu** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
