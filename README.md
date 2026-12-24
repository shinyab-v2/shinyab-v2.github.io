# Project & Learning Hub

GitHub Pages 기반의 개인 프로젝트·학습 링크 허브입니다.

## 간략 주소

- `/investment/` — Investment Workstation v2.0
- `/vocab/` — Vocab English
- `/english/` — Daily English 전체 자료, 모바일 자율학습, PC Advanced Voice 리뷰와 개인 단어장
- `/ai/` — AI 전문 개발 커리큘럼과 날짜별 전체 학습 자료
- `Daily Report` — Notion의 `Investment Workstation Briefings` 연결
- `차트 공부` — Notion의 `차트 공부 학습 기록` 연결

사용자 사이트 저장소(`shinyab-v2.github.io`)로 배포하면 주소는 다음과 같습니다.

- `https://shinyab-v2.github.io/investment/`
- `https://shinyab-v2.github.io/vocab/`
- `https://shinyab-v2.github.io/english/`
- `https://shinyab-v2.github.io/ai/`

## Daily English 주간 콘텐츠 제작 (새 채팅에서도 동일하게)

- **표준 요구사항:** [requirements/daily-english/README.md](requirements/daily-english/README.md)
- **복사해서 쓰는 간단 프롬프트:** [requirements/daily-english/QUICK_PROMPT.md](requirements/daily-english/QUICK_PROMPT.md)
- 성인 **B1–B2**와 학생 **A1–A2** 자료를 매주 7일씩 생성하며, 기존 JSON 스키마·히스토리·Voice 기능을 보존하고 Pages 배포까지 검증합니다.
- 예시: **"GitHub shinyab-v2/shinyab-v2.github.io의 Daily English 요구사항대로 차주 B1~B2·A1~A2 7일치를 만들어 main에 배포해줘."**

## AI Daily 주간 심화 강좌 제작 (새 채팅에서도 동일하게)

- **표준 요구사항:** [requirements/ai-daily/README.md](requirements/ai-daily/README.md)
- **복사해서 쓰는 간단 프롬프트:** [requirements/ai-daily/QUICK_PROMPT.md](requirements/ai-daily/QUICK_PROMPT.md)
- 20년 차 Senior AI Research Engineer / Deep Learning Architect 관점에서 **8주 마스터 커리큘럼(총 40강)**을 기반으로 매주 평일 기준 5일치 강좌를 제작합니다.
- 원리 → 수식 → Tensor Shape → 네트워크 구조 → PyTorch 저수준 코드 → 의료 초음파 실전 응용 → 검증 퀴즈(5문항) 및 반응형 Inline SVG를 포함하여 `ai/index.html`과 함께 배포합니다.
- 예시: **"GitHub shinyab-v2/shinyab-v2.github.io의 requirements/ai-daily/README.md 요구사항에 따라 Week 2 차주 AI Daily 5일치를 작성하여 main에 배포해줘."**

## Investment Workstation 보안 설정

GitHub Pages는 정적 사이트이므로 금융 데이터의 접근 권한을 보호하지 않습니다. 실제 보안 경계는 Google Apps Script 배포에서 설정해야 합니다.

1. Apps Script의 **배포 > 새 배포 > 웹 앱**을 선택합니다.
2. **다음 사용자로 실행**은 배포 소유자로 설정합니다.
3. **액세스 권한이 있는 사용자**는 `나만`으로 설정합니다.
4. 배포 후 생성된 `/exec` URL로 `data/projects.json`의 기존 `/dev` 주소만 교체합니다.
5. 시크릿 창에서 허용 계정과 다른 계정으로 열어 접근이 차단되는지 확인합니다.

`/dev` URL은 개발자·편집자 테스트용이므로 최종 링크로 사용하지 않습니다.

## 배포

1. GitHub의 `shinyab-v2.github.io` 저장소를 사용합니다.
2. 이 디렉터리의 파일을 저장소 루트에 올립니다.
3. 저장소 **Settings > Pages > Source**를 `Deploy from a branch`로 선택합니다.
4. Branch는 `main`, 폴더는 `/ (root)`로 선택하고 저장합니다.
5. 이후 `main` 브랜치에 변경 사항을 반영하면 자동으로 배포됩니다.

## 학습 이력

`data/learning-history.json`에는 홈페이지에서 사용할 공개 가능한 학습 이력만 기록합니다. `english` 항목의 문법·이디엄·읽기·어휘 데이터는 `/english/`의 날짜별 수업 목록과 PC Voice 리뷰 프롬프트를 만드는 데 사용합니다. 음성 리뷰는 선택한 수업 내용을 복사한 뒤 ChatGPT 새 채팅에서 Voice를 시작하는 방식이며, 한 번에 한 문제씩 답하고 문법·표현·발음을 교정하도록 구성되어 있습니다. AI 전문 개발 자료는 `/ai/` 아래 정적 HTML로 게시하며, 목록에는 실제 생성된 수업만 연결합니다. 데이터 소스 ID와 중복 방지 규칙은 공개 저장소에 저장하지 않습니다.
