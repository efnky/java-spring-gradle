# java-spring-gradle ✅

Spring Boot web app built with **Gradle (Groovy DSL)** (`build.gradle`).

## Expected on deploy
`build.gradle` varlığı → `Language="Java"`. İçerikte `org.springframework.boot` → **Framework=Spring Boot**. Port → **8080**. Buildpack Gradle wrapper'ı (`./gradlew bootJar`) ile fat-jar üretip çalıştırır.

## Run
```bash
./gradlew bootJar
java -jar build/libs/java-spring-gradle-1.0.0.jar   # serves on :8080
```

Pinned: Spring Boot 3.4.1, Gradle 9.6.0 (wrapper), Java 21.
