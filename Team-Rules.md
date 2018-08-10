# 데모 시나리오
1. 로그인을 시켜준다 **회원가입은 되어있는 상태**
    * `Owner`와 `User`
2. RecipeHub 홈 화면을 보여준다
3. 완성된 Recipe를 보여준다
    * `User`
4. Owner가 Recipe를 생성
    * 이 때, Recipe Create Form만 보여주고
    * **미리 생성한 Recipe 페이지로 이동**
5. User는 Owner가 생성한 Recipe 페이지로 이동
6. User가 Recipe에 Contribute
    1. User가 Step을 추가 (1순위)[](https://)
    2. User가 Step을 수정 (2순위)
7. Owner가 Approve
8. Owner가 Recipe의 완성 버튼을 누름

# Feature
### User
* 회원가입
* 로그인 

### Recipe

    하나의 Recipe는 여러개의 Step을 가짐

* 생성
    * Step 생성과 의존 관계를 가짐
* 완성

### Step
    One-to-Many, Self-Relation
    // 하나의 Step(Owner)은 
    // 여러개의 Step(Contributor)을 가질 수 있음. 

* 생성
* 생성 요청
* 수정
* 수정 요청

### Ingredient ](https://)
* 검색
    * Dummy Data 넣어두기
* 자동 완성

### Etc
* 배포 환경 구성

# 일정
* 총 작업 시간 : 10.5일

|         | Week 1   | Week 2   | Week3    |
| -       | -------- | -------- | -------- |
|  Goal   | Text     | Text     | Text     |
|Issue day| (월) BackLog: 1.5 Hr<br>(수) 광복절<br>(금) 배민세션/리뷰: 4 Hr  | (금) 리뷰: 2 Hr | (월) Tech HR: 1 Hr  |

![image alt](https://gifer.com/i/39Cg.gif =580x)

# 개발 프로세스

## Git Flow (약식)
![Git Flow 도식도](https://www.campingcoder.com/post/20180412-git-flow.png "Git Flow")

* Develop Branch는 완성된 기능
* Feature Branch는 `feature/create-user` 과 같은 형식으로 작성
* Feature 단위로 Pull request를 생성

## 진행상황 공유
* [Trello 활용](https://trello.com/b/MpBpC7kH/recipehub)
* 벽에다가 진행 상황 포스트잇으로 붙이기

## Pair Rule
* Pair 5분 * 3 Set = 45 min //  Rest = 15 min  (1SET = 1 hr)
    * 아쉬움이 남는 경우는 손을 무조건 뗀다. 
    * 다만, TEST 결과 확인까지는 OK

## Code Review
* 모두가 reviewer가 되어 online으로 code review를 한다.

![image alt](https://media.giphy.com/media/kEKcOWl8RMLde/giphy.gif)
<!-- ![image alt](https://i.imgur.com/KOXOBiN.gif) -->
