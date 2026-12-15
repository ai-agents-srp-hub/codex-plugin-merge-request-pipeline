# GitLab MR

`GL_HOST`는 확인된 GitLab 호스트, `PROJECT_ID`는 대상 프로젝트의 숫자 ID로 고정한다. SSH alias와 subgroup을 실제 호스트·프로젝트로 해석한다. `WORK_BRANCH`, `TITLE`, `BODY_FILE`은 실제 작업에서 결정한다. 토큰은 기존 glab 인증으로 전달한다.

## 생성 및 재사용

```bash
glab api --hostname "$GL_HOST" --method GET \
  "projects/$PROJECT_ID/merge_requests" \
  -f state=opened -f source_branch="$WORK_BRANCH" -f target_branch=develop
```

페이지가 여러 개면 끝까지 조회하고 source/target 프로젝트 ID도 대조한다. 정확한 기존 요청이 없을 때만 생성한다. 아래 API의 boolean은 `-F`로 전달한다. `description=@file`은 파일 내용을 읽는다.

```bash
glab api --hostname "$GL_HOST" --method POST \
  "projects/$PROJECT_ID/merge_requests" \
  -f source_branch="$WORK_BRANCH" -f target_branch=develop \
  -f title="$TITLE" -F "description=@$BODY_FILE" \
  -F remove_source_branch=false
```

응답에서 `iid`와 `web_url`을 기록한다. 전역 `id`와 프로젝트 범위 `iid`를 혼동하지 않는다. main 요청은 `source_branch=develop`, `target_branch=main`으로 동일하게 조회·생성한다.

## 소스 브랜치 보존 검증

기존 요청을 재사용할 때도 필요하면 다음처럼 자동 삭제를 해제한다.

```bash
glab api --hostname "$GL_HOST" --method PUT \
  "projects/$PROJECT_ID/merge_requests/$MR_IID" \
  -F remove_source_branch=false
```

생성·수정 후 GET으로 `should_remove_source_branch`와 `force_remove_source_branch`를 확인한다. 프로젝트가 삭제를 강제하면 요청 옵션만으로 해결했다고 보지 않는다. 권한 내 보존 방법이 없으면 정책 변경이 필요한 이유와 범위를 보고한다. 병합 직전에도 다시 확인한다.

## 병합 감지

```bash
glab api --hostname "$GL_HOST" --method GET \
  "projects/$PROJECT_ID/merge_requests/$MR_IID"
```

JSON의 `source_branch`, `target_branch`, `source_project_id`, `target_project_id`, `state`, `merged_at`을 확인한다. `state=merged`와 병합 시각이 확인되면 진행하고, `opened`이면 대기한다. `closed`이고 미병합이면 중단한다. `detailed_merge_status`는 장애 진단용이며 병합 완료의 근거를 대신하지 않는다.

## 공식 근거

- [Merge requests API: 생성·수정·조회·소스 브랜치 설정](https://docs.gitlab.com/api/merge_requests/)
- [glab api: 호스트·메서드·필드 타입·파일 입력](https://docs.gitlab.com/cli/api/)
