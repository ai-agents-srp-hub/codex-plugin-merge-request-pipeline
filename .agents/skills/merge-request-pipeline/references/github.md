# GitHub PR

`REPO`는 명시적인 `[HOST/]OWNER/REPO`, `GH_HOST`는 확인된 GitHub 호스트로 설정한다. API 호출은 `--hostname "$GH_HOST"`로 고정한다. `REMOTE`, `WORK_BRANCH`, `TITLE`, `BODY_FILE`은 실제 작업에서 결정한다. 본문은 파일로 작성해 shell 치환과 인용 문제를 피한다.

## 브랜치 보존

GitHub는 PR 생성 시 개별 `delete source branch=false` 옵션을 제공하지 않는다. 저장소의 `delete_branch_on_merge`를 조회한다.

```bash
gh api --hostname "$GH_HOST" "repos/$OWNER/$REPO_NAME" --jq '.delete_branch_on_merge'
```

`false`이면 진행한다. `true`이면 작업 브랜치와 develop 보존을 보장할 방법을 확인한다. 저장소 전체 자동 삭제 해제는 다른 PR에도 영향을 주므로 기존 권한 범위에서 처리한다. 별도 승인이 필요하면 `delete_branch_on_merge=false`로 바꿀 저장소와 영향을 구체적으로 제시한다. 개별 PR 생성 옵션으로 해결했다고 주장하지 않는다. 설정을 변경했다면 API를 다시 조회한다. 병합 대기 중 설정 변경과 브랜치 존재도 확인한다.

## 생성 및 재사용

```bash
gh pr list --repo "$REPO" --state open --base develop --head "$WORK_BRANCH" \
  --json number,url,headRefName,baseRefName,headRepository
# 정확히 일치하는 열린 요청이 없을 때만 생성
gh pr create --repo "$REPO" --base develop --head "$WORK_BRANCH" \
  --title "$TITLE" --body-file "$BODY_FILE"
```

반환 URL로 조회해 번호를 확정한다. fork가 포함되면 source 저장소까지 대조한다. main 요청은 `--base main --head develop`로 동일하게 조회·생성한다. 변경이 없다는 응답이면 중복 생성하지 않고 원격 관계를 확인해 이미 반영 여부를 보고한다.

## 병합 감지

```bash
gh pr view "$PR_NUMBER" --repo "$REPO" \
  --json number,url,state,mergedAt,mergeCommit,headRefName,baseRefName,headRepository
```

매번 같은 저장소·번호·source/target인지 확인한다. `MERGED`이고 `mergedAt`이 있을 때 다음 단계로 진행한다. `OPEN`이면 대기, `CLOSED`이고 미병합이면 중단한다. `gh pr checks --watch`는 CI 검사 대기이므로 병합 감지를 대신하지 않는다.

## 공식 근거

- [PR 상태 JSON 필드](https://cli.github.com/manual/gh_pr_view)
- [PR 생성](https://cli.github.com/manual/gh_pr_create)
- [저장소 API와 delete_branch_on_merge](https://docs.github.com/en/rest/repos/repos#update-a-repository)
