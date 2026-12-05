# Spring Boot Basics · Controllers and Thymeleaf

A small first-steps project from when I started learning Spring Boot. It covers the two ways a Spring controller can answer a request: rendering an HTML page, or returning JSON.

![Java 25](https://img.shields.io/badge/Java-25-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot 4](https://img.shields.io/badge/Spring_Boot-4.0-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-templates-005F0F?style=flat-square&logo=thymeleaf&logoColor=white)

## What it shows

| Endpoint | Controller | What happens |
| :--- | :--- | :--- |
| `GET /` | `HomeController` (`@Controller`) | Adds a value to the `Model` and renders the Thymeleaf template `index.html` with it |
| `GET /hello` | `MessageController` (`@RestController`) | Returns a `Message` object, which Spring serializes to JSON: `{"text": "Hello World"}` |

## What I learned

- The difference between `@Controller` (returns a view name) and `@RestController` (returns data as JSON)
- Passing data from a controller to a template through the `Model`
- How Spring Boot auto-configures Thymeleaf and Jackson, so neither needs setup code

## Run locally

Prerequisites: Java 25.

```bash
cd demo
./mvnw spring-boot:run
```

Then open `http://localhost:8080/` and `http://localhost:8080/hello`.

## Where this led

I built on these basics in later projects such as [Orbit](https://github.com/Neerad079/orbit), a full employee lifecycle portal with Spring Boot 4 and Thymeleaf.
