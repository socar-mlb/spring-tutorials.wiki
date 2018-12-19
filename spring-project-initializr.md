## 1. spring project initialize
- https://docs.spring.io/spring-boot/docs/2.0.3.RELEASE/reference/htmlsingle/
- https://start.spring.io/

- https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#using-boot-structuring-your-code
- main application 아래로 component scan 하여 bean 으로 등록 때문

## 2. auto config
### @EnableAutoConfiguration (@SpringBootApplication 안에 숨어 있음)
### 빈은 사실 두 단계로 나눠서 읽힘
- 1단계: @ComponentScan
- 2단계: @EnableAutoConfiguration
### @ComponentScan
- @Component
- @Configuration @Repository @Service @Controller @RestController
### @EnableAutoConfiguration
- spring.factories > org.springframework.boot.autoconfigure.EnableAutoConfiguration
- @Configuration
- @ConditionalOnXxxYyyZzz
### **@EnableAutoConfiuration** 은 ~/.gradle/caches/modules-2/files-2.1/org.springframework.boot/spring-boot-autoconfigure/2.1.1.RELEASE/b8238b78cefe6d964f996599556af9ac8669a83d/spring-boot-autoconfigure-2.1.1.RELEASE.jar!/META-INF/spring.factories 에 있는 bean들을 자동으로 등록해준다.
