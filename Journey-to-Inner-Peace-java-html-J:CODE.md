Будем использовать один из наиболее популярных языков программирования, который используется для создания различных приложений, включая веб-сайты и порталы. В этой статье мы рассмотрим, как создать простое Java-приложение для новостного портала. Мы подробно обсудим архитектуру приложения, технологии, которые нам понадобятся, и приведем пример кода.

Архитектура

Создание новостного портала требует продуманной архитектуры. Наша схема будет состоять из следующих компонентов:

Клиентская часть: интерфейс пользователя, который будет взаимодействовать с сервером через HTTP-запросы.
Серверная часть: обработка запросов, извлечение данных и отправка их клиенту. Используем Spring Boot для создания RESTful API.
База данных: хранение информации о новостях. Мы воспользуемся PostgreSQL.

Технологии

Java: основной язык программирования.
Spring Boot: для создания RESTful сервисов.
PostgreSQL: для работы с базой данных.
Thymeleaf: для рендеринга HTML-страниц на стороне сервера.
Maven: для управления зависимостями.

**Шаги по созданию новостного портала**

**1. Настройка проекта**
Создайте новый проект с помощью Spring Initializr:

Укажите Group, Artifact и добавьте зависимости:
Spring Web
Spring Data JPA
PostgreSQL Driver
Thymeleaf
Вы можете скачать готовый проект или создать его через командную строку:

curl https://start.spring.io/starter.zip -d dependencies=web,data-jpa,postgresql,thymeleaf -d groupId=com.example -d artifactId=news-portal -o news-portal.zip
unzip news-portal.zip
cd news-portal

**2. Конфигурация базы данных**
В файле application.properties настройте параметры подключения к вашей базе данных PostgreSQL:

spring.datasource.url=jdbc:postgresql://localhost:5432/news_portal
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
3. Создание модели
Создадим класс модели News, который будет представлять новость:

package com.example.newsportal.model;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;

@Entity
public class News {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String content;

    // Геттеры и сеттеры

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getContent() {
        return content;
    }

    public void setContent(String content) {
        this.content = content;
    }
}

**4. Создание репозитория**
Теперь создадим интерфейс репозитория для работы с новостями:

package com.example.newsportal.repository;

import com.example.newsportal.model.News;
import org.springframework.data.jpa.repository.JpaRepository;

public interface NewsRepository extends JpaRepository<News, Long> {
}

**5. Создание контроллера**
Теперь добавим контроллер, который будет обрабатывать HTTP-запросы:

package com.example.newsportal.controller;

import com.example.newsportal.model.News;
import com.example.newsportal.repository.NewsRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;

@Controller
public class NewsController {

    @Autowired
    private NewsRepository newsRepository;

    @GetMapping("/news")
    public String getAllNews(Model model) {
        model.addAttribute("newsList", newsRepository.findAll());
        return "news";
    }

    @PostMapping("/addNews")
    public String addNews(@RequestParam String title, @RequestParam String content) {
        News news = new News();
        news.setTitle(title);
        news.setContent(content);
        newsRepository.save(news);
        return "redirect:/news";
    }
}

**6. Создание HTML-шаблона**
Создайте файл news.html в директории src/main/resources/templates:

<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Новостной портал</title>
</head>
<body>
<h1>Новости</h1>
<form action="/addNews" method="post">
    <input type="text" name="title" placeholder="Заголовок" required>
    <textarea name="content" placeholder="Содержание" required></textarea>
    <button type="submit">Добавить новость</button>
</form>
<ul>
    <li th:each="news : ${newsList}">
        <h2 th:text="${news.title}"></h2>
        <p th:text="${news.content}"></p>
    </li>
</ul>
</body>
</html>

**7. Запуск приложения**
Запустите приложение, выполнив команду:

./mvnw spring-boot:run

Теперь вы можете открыть браузер и перейти по адресу http://localhost:8080/news, чтобы увидеть новостной портал в действии.

Создание новостного портала на Java с использованием **Spring Boot** — это отличный способ применить свои навыки программирования и научиться работать с веб-технологиями. В этой статье мы рассмотрели основные шаги, начиная от настройки проекта и заканчивая созданием простого интерфейса пользователя. С помощью Spring Boot и Thymeleaf вы сможете легко расширить функциональность вашего приложения, добавляя новые возможности.
