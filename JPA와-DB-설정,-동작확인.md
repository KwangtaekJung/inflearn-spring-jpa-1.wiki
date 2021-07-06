## JPA와 DB 설정, 동작확인
### main/resources/application.yml  
```yml
spring:
  datasource:
    url: jdbc:h2:tcp://localhost/~/jpashop
    username: sa
    password:
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
        #show_sql: true  #System.out에 출력(운영 환경에서는 사용하면 안됨.)
        format_sql: true

logging.level:
  org.hibernate.SQL: debug  #로거에 출력
  # org.hibernate.type: trace
```
- spring.jpa.hibernate.ddl-auto: create
  - 이 옵션은 애플리케이션 실행 시점에 테이블을 drop 하고, 다시 생성한다.
> 참고: 모든 로그 출력은 가급적 로거를 통해 남겨야 한다.  
> show_sql : 옵션은 System.out 에 하이버네이트 실행 SQL을 남긴다.  
> org.hibernate.SQL : 옵션은 logger를 통해 하이버네이트 실행 SQL을 남긴다.  

> 주의! application.yml 같은 yml 파일은 띄어쓰기(스페이스) 2칸으로 계층을 만듭니다. 따라서 띄어쓰기 2칸을 필수로 적어주어야 합니다.  
> 예를 들어서 아래의 datasource 는 spring: 하위에 있고 앞에 띄어쓰기 2칸이 있으므로 spring.datasource 가 됩니다. 다음 코드에 주석으로 띄어쓰기를 적어두었습니다.  

### yml 띄어쓰기 주의
```yml
spring: #띄어쓰기 없음
  datasource: #띄어쓰기 2칸
    url: jdbc:h2:tcp://localhost/~/jpashop #4칸
    username: sa
    password:
    driver-class-name: org.h2.Driver
  jpa: #띄어쓰기 2칸
    hibernate: #띄어쓰기 4칸
      ddl-auto: create #띄어쓰기 6칸
    properties: #띄어쓰기 4칸
      hibernate: #띄어쓰기 6칸
        # show_sql: true #띄어쓰기 8칸
        format_sql: true #띄어쓰기 8칸
logging.level: #띄어쓰기 없음
  org.hibernate.SQL: debug #띄어쓰기 2칸
  # org.hibernate.type: trace #띄어쓰기 2칸
```

### 실제 동작하는지 확인하기
- 회원 엔티티
```java
@Entity
@Getter @Setter
public class Member {
  @Id @GeneratedValue
  private Long id;
  private String username;
  ...
}
```
- 회원 리포지토리
```java
@Repository
public class MemberRepository {
  @PersistenceContext
  EntityManager em;
  public Long save(Member member) {
    em.persist(member);
  return member.getId();
}

  public Member find(Long id) {
    return em.find(Member.class, id);
  }
}
```
- 테스트
```java
import jpabook.jpashop.domain.Member;
import jpabook.jpashop.repository.MemberRepository;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringRunner;
import org.springframework.transaction.annotation.Transactional;
import javax.persistence.EntityManager;
@RunWith(SpringRunner.class)
@SpringBootTest
public class MemberRepositoryTest {

  @Autowired MemberRepository memberRepository;

  @Test
  @Transactional  // import org.springframework.transaction.annotation.Transactional
  @Rollback(false)
  public void testMember() {
    Member member = new Member();
    member.setUsername("memberA");
    Long savedId = memberRepository.save(member);
    Member findMember = memberRepository.find(savedId);
    Assertions.assertThat(findMember.getId()).isEqualTo(member.getId());
    Assertions.assertThat(findMember.getUsername()).isEqualTo(member.getUsername());
    Assertions.assertThat(findMember).isEqualTo(member); //JPA 엔티티 동일성 보장
  }
}
```
> 주의! @Test는 JUnit4를 사용하면 org.junit.Test를 사용하셔야 합니다. 만약 JUnit5 버전을 사용하면 그 것에 맞게 사용하시면 됩니다.  
> @Test에 @Transactonal이 붙어 있으면 테스트 종료 후 자동으로 Rollback된다. 다른 위치에서는 데이터 유지됨.  

- Entity, Repository 동작 확인
- jar 빌드해서 동작 확인
> 오류: 테스트를 실행했는데 다음과 같이 테스트를 찾을 수 없는 오류가 발생하는 경우
> No tests found for given includes: [jpabook.jpashop.MemberRepositoryTest]  
(filter.includeTestsMatching)
> 해결: 스프링 부트 2.1.x 버전을 사용하지 않고, 2.2.x 이상 버전을 사용하면 Junit5가 설치된다. 이때는  
build.gradle 마지막에 다음 내용을 추가하면 테스트를 인식할 수 있다. Junit5 부터는 build.gradle  
에 다음 내용을 추가해야 테스트가 인식된다.  

- build.gradle 마지막에 추가
```
test {
  useJUnitPlatform()
}
```
> 참고: 스프링 부트를 통해 복잡한 설정이 다 자동화 되었다. persistence.xml 도 없고, LocalContainerEntityManagerFactoryBean 도 없다. 스프링 부트를 통한 추가 설정은 스프링 부트 메뉴얼을 참고하고, 스프링 부트를 사용하지 않고 순수 스프링과 JPA 설정 방법은 자바 ORM 표준 JPA 프
로그래밍 책을 참고하자.

### 쿼리 파라미터 로그 남기기
- 로그에 다음을 추가하기 org.hibernate.type : SQL 실행 파라미터를 로그로 남긴다. (이걸로는 부족함. 외부 라이브러리도 써보자.)  
- 외부 라이브러리 사용
  - https://github.com/gavlyukovskiy/spring-boot-data-source-decorator
- 스프링 부트를 사용하면 이 라이브러리만 추가하면 된다.
  - implementation 'com.github.gavlyukovskiy:p6spy-spring-boot-starter:1.5.6'
> 참고: 쿼리 파라미터를 로그로 남기는 외부 라이브러리는 시스템 자원을 사용하므로, 개발 단계에서는 편하게 사용해도 된다.  
  하지만 운영시스템에 적용하려면 꼭 성능테스트를 하고 사용하는 것이 좋다.