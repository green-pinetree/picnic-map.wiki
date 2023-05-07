# Branch Convention
```
{type}/{fe/be}/{feature name}

ex) feat/fe/input
    fix/be/form-api
```
- main,dev 직접 푸쉬 금지
- dev 브랜치에서 동작 확인후 main으로 merge
- 급히 수정해야하는 이슈의 경우 dev 브랜치로 바로 push

# Commit Convention
## Commit Format

```
<커밋 타입>: <커밋 메세지> <관련 이슈 리스트>

ex) feat: input 컴포넌트 추가 #10
    fix: 지도 api #11
```

<aside>
💡 커밋 타입은 전부 소문자로 통일해주세요.

</aside>

## Commit Type

- config: 프로젝트 환경 세팅
- feat: 새로운 기능 추가
- fix: 버그 수정
- docs: 문서 관련
- refactor: 코드 리팩토링
- chore: 그 외 자잘한 수정
- test: 테스트 코드 관련

## Issue List

#을 이용하여 적고, 이슈들 간에는 공백으로 구분