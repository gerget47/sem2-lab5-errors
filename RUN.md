# Лабораторная работа 5

Выполнил Игорь Гергет

Из папки проекта запустите PostgreSQL и приложение с JDK 21

```powershell
docker compose up -d
.\mvnw.cmd spring-boot:run
```

API доступно на `http://localhost:8080`

События видны в консоли, WARN и ERROR также пишутся в `logs/app.log`
