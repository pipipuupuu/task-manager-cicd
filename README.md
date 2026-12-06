# task-manager-cicd

Учебное REST-приложение (Java 21, Spring Boot 3.5) для лабораторной работы по CI/CD.
CI: Jenkins (`Jenkinsfile`) и GitHub Actions (`.github/workflows/ci.yml`).

Локальная проверка: `mvn -B -ntp checkstyle:check` и `mvn -B -ntp clean verify`
(ожидается 14 модульных + 11 интеграционных тестов).
