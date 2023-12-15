@Yany Choi - 현재 도메인

```java
@Entity @Getter @Setter
public class Location {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String country;
    private String state;
    private String city;
    private String address;
}

@Entity @Getter @Setter
public class LocationMedia {

    @Id @GeneratedValue
    private Long id;
    private String url;
    @ManyToOne
    @JoinColumn(name = "location_id")
    private Location location;
}

@Entity
public class Review {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private int rating;
    private String title;
    private String text;
		@ManyToOne
    @JoinColumn(name = "location_id")
    private Location location;
		@ManyToOne
    @JoinColumn(name = "user_id")
    private User user;
}

@Entity @Getter @Setter
public class ReviewMedia {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String url;
    @ManyToOne
    @JoinColumn(name = "review_id")
    private Review review;
}

@Entity
public class User {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    @Column(unique = true)
    private String email;
    private String profileImageUrl;
    private int age;
    @Enumerated(EnumType.STRING)
    private Gender gender;
    @Enumerated(EnumType.STRING)
    private UserRole userRole;
}
```
도메인을 현재 크게 4가지로 나눠놨어요.

User : 유저 정보, 회원가입, 추후 사장님 계정, 어드민 계정 관리

Location : 가게 정보

Review : 리뷰, 평점 모음

Map : 현재 작성 안함, 크롤링한 정보를 토대로 DB에 추가 예정 관련해서 @김대훈 님 스키마 부탁드려요

보완이 필요한 부분이 보이시면 말씀 부탁드립니다

@Yany Choi - 인프라 구성 현황
개발환경 구축 중…

https://poppin-dev.yanychoi.site/api/ 개발환경 스프링 서버 도메인입니다.

여기에 [로그인](https://monitor.yanychoi.site/)하시면 관련 메트릭 확인 가능해요. (옆 메뉴 → Dashboards 클릭 → Spring Boot Statistics → 왼쪽 위 Instance 섹션에 poppin-backend-svc.poppin-dev.svc.cluster.local:8080

로그인 정보

ID : poppin PW : poppin

로그 수집기는 아직 생성을 안했어요. 주말에 생성을 해놓을게요.

플러터 로그 수집 관련해서 찾으면 @다인 양 님께 말씀드릴게요!

@희상 문 님 로컬에서 스프링 돌리실때는 로컬에서 MySQL 사용하시면 좋을 것 같아요!

Docker 설치해서 테스트하시면 편하게 하실 수 있어요.

설치 관련해서는 [링크](https://velog.io/@hanjuli94/%EC%9C%88%EB%8F%84%EC%9A%B0%EC%97%90%EC%84%9C-%EB%8F%84%EC%BB%A4-%EC%8B%A4%EC%8A%B5%ED%95%98%EA%B8%B0)를 참고해주세요.

아래 커맨드를 치시면 MySQL 컨테이너가 생성돼요.



docker run -d -p 3306:3306 --name mysql -e MYSQL_ROOT_PASSWORD=1234 mysql:8.0
도커 사용이 불가능하면 말씀해주세요, AWS에서 DB 할당 받아서 주소랑 계정 알려드릴게요.

+배포 자동화

현재 Github Actions을 이용해서 배포 자동화 파이프라인을 만들고 있어요. backend-server 레포의 main 브랜치로 커밋하시면, 자동으로 도커 컨테이너 이미지가 생성되고 있습니다. 그러니 신중한 커밋 부탁드릴게요! 추후 서버로 배포하는 파이프라인까지 추가할 예정입니다. 급한 일은 아니니 신경쓰지 않으셔도 돼요.

@다인 양 - Figma 와이어프레임
[poppin](https://www.figma.com/file/dRu27vuI8XUkYxE1viK2UC/poppin?type=design&node-id=0-1&mode=design&t=AqFzWVXtz4LNOpsQ-0) 

실시간 검색어 : 지역 특색 버튼 옆에

Mypage : 일체형으로, 패딩 너무 큼

@희상 문 - Spring 공부 진행척도
스프링 입문, 스프링 핵심 원리 완료

JPA 학습중..

다음 회의까지 학습 완료할 예정

@김대훈, @차민준 남 - 크롤링 진행도
이번주 진행상황 없음

피드백 적용 해야할 것
최용환

인프라 구성 현황

개발환경 스프링 서버 도메인 : https://poppin-dev.yanychoi.site/api/ -> @희상 문 이 코드 업데이트하면 여기에 업데이트 됨

코드 업데이트

@희상 문 이 branch에 commit을 해주면 되는데 main commit에 절대 하면 안됨 -> branch에 commit을 하면 @Yany Choi 이 확인한 다음 직접 추가할 예정

양다인

액션 버튼은 하나로 있다가 누르면 펼쳐지는 형식으로 변경하면 좋을듯

목록 padding이 너무 크고 뒤에 배경과 연결되면 좋겠다.

다음 회의 까지
최용환 : 로그 수집기 제작

차민준 : 1차 구현 기능 당 1줄씩으로 정리

문희상 : Spring  공부 하던거 이어 하기, JPA 완벽 공부

김대훈 : MongoDB 제대로 공부하기

양다인 : 피드백 적용