## Integrate dependency into your custom microservice

Make your own service main method. 
```java
@SpringBootApplication
@EnableEurekaClient
@RestController
@EnableSwagger2
public class MyCustomAgentApp implements CommandLineRunner {

    public static void main(String[] args) {
        new SpringApplication(MyCustomAgentApp.class).run(args);
    }

    @Override
    public void run(String... arg0) {
        if (arg0.length > 0 && arg0[0].equals("exitcode")) {
            throw new ExitException();
        }
    }

    class ExitException extends RuntimeException implements ExitCodeGenerator {
        private static final long serialVersionUID = 1L;

        @Override
        public int getExitCode() {
            return 10;
        }

    }
}
```




Annotate MyCustomAgentApp main class with:
```java
@ComponentScan(basePackages = {
        "com.github.dinuta.estuary.agent",
        "com.github.dinuta.estuary.agent.api",
        "com.github.dinuta.estuary.agent.configuration",
        "com.github.dinuta.estuary.agent.component"
       
        ... add your other custom controllers and configs here
})
```