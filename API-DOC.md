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
    "subscriber" : {
        "email": "{email}",
        "repository_url": "{repository_url}",
        "branch":"{branch_name}"
    },
  "interval_secs" : "{seconds}"
}
```
requeried: `repository_url`, `email`


## 링크 삭제

**Request**

```json
DELETE /check

{
    "subscriber" : {
        "email": "{email}",
        "repository_url": "{repository_url}",
        "branch":"{branch_name}"
    }
}
```

requeried: `repository_url`, `email`