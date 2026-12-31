# MealPlanning (fork)

더존비즈온 Cloud DX Academy 6기 최종 팀 프로젝트입니다.
식비 예산에서 레시피와 장보기까지 연결한 웹앱입니다.
5인 팀으로 2026.06.29부터 2026.08.26까지 진행했고, 더존비즈온 · 한국표준협회 최우수상을 받았습니다.

- 원본 저장소: [happyInit/food-budget-app](https://github.com/happyInit/food-budget-app)
- 라이브 데모: [app.mealbong.cloud](https://app.mealbong.cloud)
- 프로젝트 정리: [geonu.site/projects/mealplanning](https://geonu.site/projects/mealplanning/)

## 이 fork에서 내 역할

AI/ML을 맡아, 팀 회의에서 정한 핵심 AI 기능의 PoC·구현 방안·실제 구현·트러블슈팅을 했습니다.

- 재료 인식 모델의 자동 라벨 기준 F1 0.979를 그대로 믿지 않고, 자동 초안 50건을 직접 교정해 다시 재니 0.849였습니다. 규칙을 보강해 0.924로 올리고 레시피 재료 정리에 적용했습니다.
- 응답 검증 오탐 원인을 분석해 근거 범위 수정을 결정했고, 같은 275건에서 통과가 166건에서 247건으로 늘었습니다.
- LLM 15종의 비교 기준을 정하고, 누적 1,750건 기록으로 기능별 모델을 골랐습니다.
- 추천 이벤트의 session_id 누락 44건을 화면 → API → 저장 → 학습 데이터 순서로 추적해 전달 경로를 고쳤습니다.
- 서버 → Docker Compose → 쿠버네티스 → Amazon EKS까지 네 환경을 거치며, 맡은 AI 기능을 환경마다 맞췄습니다.

## 팀 범위

Amazon EKS · Argo CD · CI/CD · Prometheus · Grafana 실행 환경은 구성 방향과 도구를 팀 회의에서 함께 정했고, 구현·운영은 역할 분담에 따라 담당 팀원이 맡았습니다.
이 README에서는 해당 범위를 제 기여로 적지 않았습니다.

## 참고

이 저장소는 원본 저장소의 개인 fork입니다.
원본보다 최신 상태가 아닐 수 있으니, 최신 코드는 원본 저장소를 확인해 주세요.