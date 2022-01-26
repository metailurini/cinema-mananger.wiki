- *Create Controller*
  - goto `./src/main/java/com/j05promax/cinema/controller` folder
  - create any class name what you like with suffix is `Controller.java`
    exp:
    ```java
    package com.j05promax.cinema.controller;
    
    import org.springframework.stereotype.Controller;
    import org.springframework.ui.Model;
    import org.springframework.web.bind.annotation.GetMapping;
    import org.springframework.web.bind.annotation.RequestParam;
    
    @Controller
    public class HelloController {
    
        // this one is route path
        GetMapping("/hello")
        public String hello() {
            // this one will return name of template
            return "hello";
        }
    
    }
    ```
- *Create View*
  - goto `./src/main/resources/templates/` folder
  - create templates name with above value function returned: `hello.html`
  ```
  ../
  cinema-mananger/
  | .git/
  | .mvn/
  | src/
  | | main/
  | | | java/
  | | | | com/
  | | | | | j05promax/
  | | | | | | cinema/
  | | | | | | | config/
  | | | | | | | controller/
  | | | | | | | | .keep
  | | | | | | | | HelloController.java
                  ^^^^^^^^^^^^^^^^^^^^

  | | | | | | | model/
  | | | | | | | service/
  | | | | | | | util/
  | | | | | | | CinemaManagerApplication.java
  | | | resources/
  | | | | static/
  | | | | templates/
  | | | | | hello.html
            ^^^^^^^^^^

  | | | | application.properties
  | | test/
  | target/
  | mvnw*
  | .gitignore
  | LICENSE
  | README.md
  | mvnw.cmd
  | pom.xml
  ```

  *hello.html*
  ```java
  <!DOCTYPE HTML>
  <!-- keep this line -->
  <html xmlns:th="http://www.thymeleaf.org">
  <!-- ============== -->
  <head> 
      <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
  </head>
  <body>
  	<!-- Put ya html code to there -->
  </body>
  </html>
  ```
