### thymeleaf 템플릿 엔진
- thymeleaf 공식 사이트: https://www.thymeleaf.org/
- 스프링 공식 튜토리얼: https://spring.io/guides/gs/serving-web-content/
- 스프링부트 메뉴얼: https://docs.spring.io/spring-boot/docs/2.1.6.RELEASE/reference/html/boot-features-developing-web-applications.html#boot-features-spring-mvc-templateengines  

- 스프링 부트 thymeleaf viewName 매핑
  - resources:templates/ +{ViewName}+ .html

### 정적 리소스
- index.html 하나 만들기
  - static/index.html

> 참고: spring-boot-devtools 라이브러리를 추가하면, html 파일을 컴파일만 해주면 서버 재시작 없이 View 파일 변경이 가능하다.  
> 인텔리J 컴파일 방법: 메뉴 build Recompile