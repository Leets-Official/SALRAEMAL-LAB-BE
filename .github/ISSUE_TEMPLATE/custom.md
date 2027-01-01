---
name: Custom issue template
about: Describe this issue template's purpose here.
title: "[CHORE] "
labels: ''
assignees: ''

---

---
name: '설정 · 문서 · 리팩터링'
about: '초기 세팅, 문서 변경, 코드 정리, 테스트와 자동화 작업에 사용'
title: '[CHORE] '
labels: ''
assignees: ''
---

<!-- 문서 작업은 [docs], 리팩터링은 [refactor], 테스트는 [test] 등으로 제목 앞부분을 바꿔 주세요. -->

## 작업 목적

<!-- 예시: 팀원이 같은 명령으로 로컬 DB를 실행할 수 있도록 개발 환경을 통일합니다. -->

## 할 일

- [ ] TODO

## 영향 범위

<!-- 관련 설정 파일, 도메인, GitHub Actions, 팀원이 따로 해야 할 설정 등 -->

## DB 변경

<!-- 해당 항목 하나만 선택하고 변경이 있다면 대상 테이블과 적용 순서 작성 -->

- [ ] DB 구조 변경 없음
- [ ] DB 구조 변경 있음

## 완료 기준

<!-- 예시: 다른 팀원이 README만 보고 DB와 서버를 실행할 수 있습니다. -->

- [ ] TODO

## 확인 방법

<!-- 해당하는 항목만 남기세요. Gradle 예시는 macOS·Linux 기준이며 Windows에서는 .\gradlew.bat 사용 -->

- [ ] 변경 파일 형식 검사 `git diff --check`
- [ ] 빌드 및 테스트 `./gradlew build`
- [ ] Spotless 적용 시 서식 검사 `./gradlew spotlessCheck`
- [ ] 설정 적용 또는 문서의 실행 절차 직접 확인

## 관련 작업

<!-- 기능 ID와 작업보드 번호는 GitHub 이슈 번호와 별개입니다. 해당하는 항목만 작성하세요. -->

- 관련 기능 ID 또는 작업보드 번호:
- 관련 도메인:
- 참고 자료:

<!-- 실제 비밀번호, 토큰, 공유 링크, 사용자 정보, 구매 내역 사진은 첨부하지 마세요. -->
