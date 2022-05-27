### 멤버
- ios : Jason
- Backend : BC. Nori


## 그라운드 룰


### 스크럼
- 오전 스크럼 : 10:00 
- 오후 스크럼 : 17:00
- 한명씩 돌아가면서 Wiki 회의록 작성 

<br>

### 브랜치 전략

```
team-05
 | 
 | - develop-iOS (개발)
 |     |
 |     | - iOS-#이슈번호
 |  
 | - deploy (배포)
 | - develop-BE (개발)
       |
       | - BE-#이슈번호
 
```      
      
      
 ### 커밋 규칙
 
 ```
feat :sparkles:: 제목
 
 - 내용1
 - 내용2
 ```
#### 커밋 템플릿 적용 방법
`git config --local commit.template .gitcommit`
  * **현재 프로젝트**에서 `.gitcommit` 파일을 커밋 템플릿으로 사용한다

<br>

### PR 제목 규칙

- [Team-05][iOS] or [Team-05][BE]
