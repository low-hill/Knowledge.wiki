Spring Boot에서 Tomcat의 구성과 설정을 최적화하여 애플리케이션의 성능과 리소스 활용도를 높여야 한다. 다음과 같은 방법으로 Tomcat을 튜닝할 수 있다.
> 스레드 풀 설정

> NIO 또는 APR 커넥터 사용

> JVM 최적화
  
## 

## 1. 스레드 풀 설정

**configuration 파일을 통한 설정**

***

Spring Boot 애플리케이션에서 애플리케이션에 대한 스레드 처리를 최적화하도록 내장된 Tomcat 서버를 구성해야 한다. 

Tomcat 스레드 설정을 구성하려면 application.properties 또는 application.yml 파일에서 server.tomcat 속성을 사용한다. 주요 속성은 다음과 같다.

* server.tomcat.threads.max: 스레드 풀의 최대 스레드 수를 설정
* server.tomcat.threads.min-spare: 스레드 풀에 대기중인 최소 스레드 수를 설정
* server.tomcat.accept-count: 들어오는 연결 요청에 대한 최대 대기열 길이를 설정

**Executor를 통한 설정** 

***

Spring Boot 애플리케이션에서 executor Bean을 생성 및 구성하여 스레드 풀을 유연하게 관리할 수 있다.

```
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

@Configuration
public class ExecutorConfig {
    @Bean
    public ThreadPoolTaskExecutor threadPoolTaskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(200);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("custom-executor-");
        return executor;
    }
}
```


## 2. NIO 혹은 APR Connectors 설정




Reference
* [3 Ways to tune Apache Tomcat in Spring Boot](https://medium.com/@dharampro/3-ways-to-tune-apache-tomcat-in-spring-boot-891691915cb2)
* [server.tomcat](https://docs.spring.io/spring-boot/docs/current/reference/html/application-properties.html#appendix.application-properties.server)