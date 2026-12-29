### 만든 기능도, '정상' 표시도 가설로 보고 실제로 동작하는지 끝까지 검증하는 백엔드·DevOps 개발자 권민찬입니다.

- 중앙대학교 소프트웨어학부 · 화이트햇스쿨 4기 · 멋쟁이사자처럼 14기 BE
- SQLD, 네트워크관리사 2급, 리눅스마스터 2급
- IoT 가전분야 캡스톤디자인 경진대회 아이디어상, 중앙대 경영경제대학 창업 공모전 우수상

## 주요 프로젝트

| 프로젝트 | 역할 | 한 줄 성과 |
| --- | --- | --- |
| DrimFlow (Spring 앱에 넣어 쓰는 워크플로 엔진, 비공개) | 메인 엔진/실행 파트 · 내 PR 52건 · 팀 전체 테스트 1,308개 | 실패한 주문의 재고 차감까지 묶음 롤백, 동시 승인 신호는 DB 제약으로 한 번만 반영 |
| [DrimFlow 고도화 (postgres-backup-dr-lab)](https://github.com/tronve/postgres-backup-dr-lab) | 개인 프로젝트 · 서버 안정성, AWS와 Kubernetes 배포, 보안 점검 | DB 서버를 지워도 55\~58초 뒤 재개(첫 수동 복구 15분 45초), 커밋 뒤 12\~48초에 배포하고 버전 교체 6회에서 멈춘 주문 0건, AWS 침입 시험의 열린 길 6 → 0가지 |
| [EKS 공급망 보안 실증](https://github.com/WHS4-learning-crew/whitehat-supply-chain-security) | 8인 팀 PM · CI/권한 | Ready인데 막지 못하던 정책 3건을 찾아 고쳐 시나리오 11/11 차단·탐지 |
| [seccomp-perf](https://github.com/tronve/seccomp-perf) | 4인 팀 PM · 커널 패치 · 측정 | 거부 캐시 패치 7개로 거부 검사 595ns → 90ns(85% 감소) |
| [온담](https://github.com/Dream-of-WildGeese/Wild_Geese_back) | 백엔드 · 내 PR 45건 | 6개 도메인 API·AWS 배포, 폴백이 숨긴 AI 장애를 로그로 규명 |
| [사자록](https://github.com/likelion14th-Sajahou/Sajahou_back) | 백엔드 · 내 PR 29건 | AI 근거 원문 대조로 지어낸 인용 차단, AI 호출과 DB 트랜잭션 분리 |
| [Tour De Run](https://github.com/TourDeRun/TourDeRun) | 4인 팀 PM · Firebase 보안 규칙 | 서버 없이 보안 규칙만으로 팀 기능 13개를 최소 권한으로 구현 |
| [미리살핌](https://github.com/2026-finance-ai-challenge-team-1234/Backend) | DB 설계/구축 | Django 모델 11개, 배포 DB의 pgvector 지원을 실측해 아키텍처 확정 |

## Minchan's Skill Set

### Backend
<p align="left">
<a href="https://www.java.com" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/java/java-original.svg" alt="Java" width="40" height="40"/></a>
<a href="https://spring.io/projects/spring-boot" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/spring/spring-original.svg" alt="Spring Boot" width="40" height="40"/></a>
<a href="https://www.postgresql.org" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" width="40" height="40"/></a>
<a href="https://www.mysql.com" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mysql/mysql-original.svg" alt="MySQL" width="40" height="40"/></a>
<a href="https://flywaydb.org" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/flyway/flyway-original.svg" alt="Flyway" width="40" height="40"/></a>
</p>

### DevOps / Infra
<p align="left">
<a href="https://aws.amazon.com" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/amazonwebservices/amazonwebservices-original.svg" alt="AWS" width="40" height="40"/></a>
<a href="https://kubernetes.io" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/kubernetes/kubernetes-original.svg" alt="Kubernetes (EKS)" width="40" height="40"/></a>
<a href="https://helm.sh" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/helm/helm-original.svg" alt="Helm" width="40" height="40"/></a>
<a href="https://argo-cd.readthedocs.io" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/argocd/argocd-original.svg" alt="Argo CD" width="40" height="40"/></a>
<a href="https://developer.hashicorp.com/terraform" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/terraform/terraform-original.svg" alt="Terraform" width="40" height="40"/></a>
<a href="https://www.docker.com" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" alt="Docker" width="40" height="40"/></a>
<a href="https://nginx.org" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nginx/nginx-original.svg" alt="Nginx" width="40" height="40"/></a>
<a href="https://github.com/features/actions" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/githubactions/githubactions-original.svg" alt="GitHub Actions" width="40" height="40"/></a>
<a href="https://www.ansible.com" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/ansible/ansible-original.svg" alt="Ansible" width="40" height="40"/></a>
<a href="https://prometheus.io" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/prometheus/prometheus-original.svg" alt="Prometheus" width="40" height="40"/></a>
<a href="https://grafana.com" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/grafana/grafana-original.svg" alt="Grafana" width="40" height="40"/></a>
<a href="https://ubuntu.com" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/ubuntu/ubuntu-original.svg" alt="Ubuntu" width="40" height="40"/></a>
<a href="https://www.linux.org" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" alt="Linux" width="40" height="40"/></a>
<a href="https://www.gnu.org/software/bash" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/bash/bash-original.svg" alt="Shell" width="40" height="40"/></a>
<a href="https://git-scm.com" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" alt="Git" width="40" height="40"/></a>
</p>

### Cloud Security
<p align="left">
<img src="https://img.shields.io/badge/Kyverno-1F6FEB?style=flat-square&logo=kubernetes&logoColor=white" alt="Kyverno"/>
<img src="https://img.shields.io/badge/Cosign-6B3FA0?style=flat-square&logoColor=white" alt="Cosign"/>
<img src="https://img.shields.io/badge/Falco-00AEC7?style=flat-square&logo=falco&logoColor=white" alt="Falco"/>
<img src="https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=trivy&logoColor=white" alt="Trivy"/>
<img src="https://img.shields.io/badge/Gitleaks-D2283C?style=flat-square&logoColor=white" alt="Gitleaks"/>
<img src="https://img.shields.io/badge/IAM%20(OIDC)-232F3E?style=flat-square&logoColor=white" alt="IAM OIDC"/>
</p>

### Etc
<p align="left">
<a href="https://en.wikipedia.org/wiki/C_(programming_language)" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/c/c-original.svg" alt="C (Linux kernel)" width="40" height="40"/></a>
<a href="https://kotlinlang.org" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/kotlin/kotlin-original.svg" alt="Kotlin" width="40" height="40"/></a>
<a href="https://developer.android.com/jetpack/compose" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jetpackcompose/jetpackcompose-original.svg" alt="Jetpack Compose" width="40" height="40"/></a>
<a href="https://firebase.google.com" target="_blank"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/firebase/firebase-original.svg" alt="Firebase" width="40" height="40"/></a>
</p>

## Github Stats

<p align="left">
<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=tronve&theme=github_dark" alt="tronve's GitHub profile summary"/>
</p>
<p align="left">
<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=tronve&theme=github_dark" alt="tronve's GitHub stats" height="180"/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=tronve&theme=github_dark" alt="tronve's top languages by commit" height="180"/>
</p>

## Connect with me

<p align="left">
<a href="mailto:tronve@naver.com"><img src="https://img.shields.io/badge/Naver%20Mail-03C75A?style=for-the-badge&logo=naver&logoColor=white" alt="Naver Mail"/></a>
<a href="https://github.com/tronve"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
</p>
