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

### Ingredient
* 검색
    * Dummy Data 넣어두기
* 자동 완성

### Etc
* 배포 환경 구성
