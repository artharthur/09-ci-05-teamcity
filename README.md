# Домашнее задание к занятию 5 «TeamCity»

---

## Описание

Настроен CI/CD пайплайн в TeamCity для Java-проекта с деплоем артефактов в Nexus.

## Инфраструктура

| Сервер | IP | Назначение |
|--------|-----|------------|
| teamcity-server | 192.168.1.94:8111 | TeamCity Server (Docker) |
| teamcity-agent | 192.168.1.61 | TeamCity Agent |
| nexus | 192.168.1.66:8081 | Nexus Repository |

## Репозиторий

https://github.com/artharthur/example-teamcity

## Выполнение

### 1. Создание проекта в TeamCity

Создал проект из fork репозитория, TeamCity автоматически обнаружил Maven.

![Создание проекта](screenshots/01-create-project-url.png)

![Autodetect Maven](screenshots/02-autodetect-maven.png)

### 2. Первая сборка

Добавил build step и запустил первую сборку master — 5 тестов прошли.

![Build step добавлен](screenshots/03-build-step-added.png)

![Первая сборка](screenshots/04-first-build-master.png)

### 3. Условия сборки

Настроил два build step с условиями:
- `clean test` — для всех веток кроме master
- `clean deploy` — только для master

![Условия сборки](screenshots/05-build-conditions.png)

### 4. Настройка Maven settings

Загрузил settings.xml с кредами для Nexus.

![Maven settings](screenshots/06-maven-settings.png)

### 5. Настройка pom.xml

Обновил pom.xml — указал URL локального Nexus в distributionManagement.

![pom.xml с Nexus](screenshots/07-pom-xml-nexus.png)

### 6. Деплой в Nexus

Артефакт успешно задеплоен в Nexus.

![Артефакт в Nexus](screenshots/08-nexus-artifact.png)

### 7. Versioned Settings

Включил хранение конфигурации в репозитории.

![Versioned Settings](screenshots/09-versioned-settings.png)

### 8. Feature ветка

Создал ветку feature/add_reply, добавил метод sayHunter() и тест.

![Сборка feature](screenshots/12-feature-build-success.png)

### 9. Merge в master

Смержил feature в master, финальная сборка успешна.

![JAR артефакты](screenshots/14-jar-artifact.png)

![Финальная сборка](screenshots/15-final-build-success.png)

### 10. Конфигурация в репозитории

Конфигурация TeamCity хранится в `.teamcity/settings.kts`.

![Конфигурация в репо](screenshots/16-config-in-repo.png)

---
