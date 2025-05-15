## 헬스체크

**Request**

```json
GET /health
```

## 링크 등록

**Request**
```json
POST /check

{
  "repo_url" : "{repository_url}",
  "branch" : "{branch_name}",
  "interval_secs" : "{seconds}"
}
```
requeried: `repo_url`, `interval_secs`


## 링크 삭제

**Request**

```json
DELETE /cancel

{
  "repo_url" : "{repository_url}",
  "branch" : "{branch_name}"
}
```

requeried: `repo_url`
