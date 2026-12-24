# 손수경 · Son Sugyeong

**시스템·클라우드 보안 엔지니어를 목표로 공부하고 있습니다.**

성신여자대학교 융합보안공학과 재학  
NSSEC Lab 학부연구생 (2025.12–현재)

시스템의 동작 구조를 이해하고, 실제 환경에서 보안 도구의 판단과 설정을 검증하는 데 관심이 있습니다.

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-README%3A%20handssu-244A76?style=for-the-badge&logo=githubpages&logoColor=white)](https://handssu.github.io/)

## 주요 경험

### 컨테이너 취약점 영향 평가 | MobiSec 2026

**국제학술대회 제1저자 · 포스터 발표**

- 논문 제목: LLM Based Container Vulnerability Assessment With and Without Application Source Code: A Case Study
- Caddy, Traefik, Prometheus의 CVE 6건을 대상으로 LLM 기반 취약점 영향 평가 실험 수행
- 소스 코드 제공 여부에 따른 총 60회 실험 및 인용 근거 검증 (유효 응답 58회)
- 유효 응답 기준 판단 보류율 46.4% → 10.0% 확인
- 국제학술대회 영어 포스터 발표 및 질의응답

같은 결론을 내린 응답도 판단 근거가 달라질 수 있음을 확인했습니다. 이번 사례에 실제 영향이 확인된 취약점은 포함되지 않았으므로 탐지 정확도에 대한 결론은 제한됩니다.

### AI 기반 웹 공격 탐지 도구 | 한이음 드림업 2026

**팀장 · 공모전 장려상**

- Hugging Face SecureBERT 2.0 기본 모델을 웹 공격 분류용으로 파인튜닝
- 팀의 웹 공격 탐지 시스템을 로컬 서버에서 실행하여 정상 및 공격 요청 3,870건 분석
- 한글 정상 요청이 기존 오탐률 산출에서 제외된 사실을 발견하고 팀에 공유
- 오탐률 개선과 일부 공격 유형의 재현율 하락을 함께 검토
- GitHub·Notion 협업 환경 구성, 진행 상황 점검, 최종 결과물 취합

### TLS 1.3 동적 리키잉 연구 | CISC-S’26

**국내학술대회 제1저자 · 포스터 발표**

- 논문 제목: PQC 전환 환경에서 TLS 1.3 동적 리키잉(Rekeying)의 구조적 한계와 개선 방안
- PQC 전환 환경에서 TLS 1.3 KeyUpdate의 사후 손상 안전성(PCS) 한계 분석
- 세션 유지 시간 및 누적 전송량에 따라 새 하이브리드 핸드셰이크를 유도하는 미들웨어 모델 제안
- 보안성 향상 가능성과 재연결에 따른 연산·통신 비용의 균형 검토

### 웹 CTF 출제 및 운영 | 2025–2026

**3개 대회 · 웹 문제 5개 출제**

| 대회 | 문제 | 사용 기술 |
| --- | --- | --- |
| 2026 SEGment CTF | Global Search, Back Office | Flask, Node.js, Docker Compose |
| 2025 KoS CTF (웹 부문 팀장) | dinorunner, 산중호걸(?) | Express, Flask, Docker Compose |
| 2025 융보공 CTF | 안놔의 일상 | Flask, SQLite |

모든 문제를 직접 기획·개발하고, Docker 환경 구성부터 드림핵 업로드 및 버그 수정까지 수행했습니다.
KoS CTF와 SEGment CTF에서 출제한 문제 중 두 문제는 Dreamhack에서 공개되어 있으며, 아래 링크를 통해 확인하실 수 있습니다.
- KoS CTF — [산중호걸(?)](https://dreamhack.io/wargame/challenges/2409?utm_source=chatgpt.com)
- SEGment CTF — [Back-Office](https://dreamhack.io/wargame/challenges/3256?utm_source=chatgpt.com)

## 학술 발표

| 학술대회 | 논문명 | 역할 |
| --- | --- | --- |
| MobiSec 2026 | LLM-Based Container Vulnerability Assessment With and Without Application Source Code: A Case Study | 제1저자 |
| CISC-S’26 | PQC 전환 환경에서 TLS 1.3 동적 리키잉(Rekeying)의 구조적 한계와 개선 방안 | 제1저자 |

## 기술 및 도구

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

| 분야 | 활용 기술 |
| --- | --- |
| 시스템·가상화 | Linux (Ubuntu), Windows Server, VMware |
| 컨테이너 | Docker, Docker Compose |
| 보안 분석 | Burp Suite, Wireshark, Kali Linux |
| 프로그래밍 및 협업 | Python, C, Git, GitHub, Notion |
| 학습 중 | AWS, Kubernetes, Bash |

## 주요 수상

- 2026 한이음 드림업 공모전 장려상
- 2025 CSE-H-CON 우수상
- 2025 융보공 CTF 저학년부 1등
- 2024 융보공 CTF 동상

## 연락처

- 이메일 · 20240951@sungshin.ac.kr
- 포트폴리오 · [handssu.github.io](https://handssu.github.io/)
- GitHub · [github.com/handssu](https://github.com/handssu)
