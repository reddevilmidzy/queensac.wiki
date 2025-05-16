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
requeried: `repo_url`


## 링크 삭제

**Request**

```json
DELETE /check

{
  "repo_url" : "{repository_url}",
  "branch" : "{branch_name}"
}
```

requeried: `repo_url`
