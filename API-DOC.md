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
  "interval_secs" : "{seconds}"
}
```

## 링크 삭제

**Request**

```json
DELETE /cancel

{
  "repo_url" : "{repository_url}"
}
```