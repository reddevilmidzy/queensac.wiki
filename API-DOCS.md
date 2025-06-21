Welcome to the queensac wiki!

# API DOCS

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
    }
}
```
requeried: `repository_url`, `email`

<br>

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

<br>

## 실시간 확인


**Request**
```json
GET /stream?repo_url={repo_url}&branch={branch}

{
  "repo_url":"{repo_url}",
  "branch":"{branch}"
}
```
requeried: `repo_url`