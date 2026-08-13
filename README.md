# PLIT 🎮

> WebSocket 기반 실시간 리그 오브 레전드 매칭 플랫폼

롤을 잘 모르는 상태에서 용감하게 뛰어든 롤 매칭 플랫폼입니다.
전적 검색, 팀 매칭, 클랜 기능을 한 서비스에 통합했습니다.

ℹ️ 짧은 기간(1개월) 안에 기능 구현을 우선한 프로젝트라, 하드코딩된 부분과 구조 개선이 필요한 지점들이 남아있습니다.
어떤 부분을 어떻게 개선하고 싶은지 구체적인 계획은 하단 `개선 계획` 항목에 정리했습니다.

---

## 🏆 성과
- 멀티캠퍼스 백엔드 개발자 과정 최종 프로젝트 **최우수상 (1등)**

---

## 🛠 기술 스택
| 분류 | 기술 |
|------|------|
| Language | Java 21 |
| Framework | Spring Boot 3, JPA |
| Database | MySQL |
| Infra | AWS EC2, AWS S3 |
| Frontend | Thymeleaf |
| Realtime | WebSocket |

---

## 👥 팀 구성
| 역할 | 인원 |
|------|------|
| Backend | 5명 |

---

## 담당 기능 (김우영)

### 🔍 전적 검색
- Riot API 연동 전적 검색 기능 전담
- Personal Key 호출 제한 환경에서 단계적 해결
  - 화면 로딩 시 필요 데이터 우선 호출
  - 검색된 유저 데이터 DB 캐싱으로 재호출 최소화
  - 정적 리소스 S3/static 분리 및 CDN 적용
  - Riot 업데이트 시간대 피한 스케줄링 자동 갱신 설계
- 전적 검색 페이지 Thymeleaf 화면 구현

**전적 검색**

<img width="500" alt="전적검색" src="https://github.com/user-attachments/assets/c4062d0c-5206-4cd6-b52a-395b80e1a421" />

**게임 상세 페이지**

<img width="500" alt="상세페이지자세히" src="https://github.com/user-attachments/assets/616ffdd9-c6b9-4731-bc7f-63102f1f3243" />

### 🚀 인프라 / 배포
- AWS EC2 배포 참여
- AWS S3 전담

---

## 🔧 개선 계획
- **스펠/룬/와드 통계 하드코딩** -> `match-v5` 응답에 이미 포함된 `participant.perks`, `summonerSpells`, `wardsPlaced` 등을 DTO에 매핑하는 방식으로 교체 예정
- **티어 정보 하드코딩** -> league-v4 호출 시 매치당 참가자 10명 분의 추가 조회가 필요해 Rate Limit 제약이 있음. Production Key 발급 완료 시 소환사별 티어 정보를 DB에 캐싱하고 배치로 주기 갱신하는 구조로 전환 예정
- **Production Key 발급 대응** -> 발급 완료 후 API 제한 해소에 맞춰 재배포 및 캐싱 전략 재설계
- **Redis 캐싱 적용 (PoC 진행)** -> 현재 DB 캐싱 위주 구조를 Redis로 전환해 데이터 조회 속도 개선방안 검토 중
- **사용자 정보 자동 갱신 스케줄링 고도화** -> 현재 수동/제한적으로 처리 중인 갱신 로직을 스케줄러 기반 자동화로 개선

---

## 📅 프로젝트 기간
2025.06 ~ 2025.07 (1개월)
