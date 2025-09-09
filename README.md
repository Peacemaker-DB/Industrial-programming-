# Практическое задание № 1 Борисов Денис Александрович ЭФМО-01-25
Цель
Развернуть рабочее окружение Go на Windows, создать минимальный HTTP-сервис на net/http, подключить и использовать внешнюю зависимость, собрать и проверить приложение.

Задание
    • Установить Go и Git, проверить версии.
    • Инициализировать модуль Go в новом проекте.
    • Реализовать HTTP-сервер с маршрутами /hello (текст) и /user (JSON).
    • Подключить внешнюю библиотеку (генерация UUID) и использовать её в /user.
    • Запустить и проверить ответы curl/браузером.
    • Собрать бинарник .exe и подготовить README и отчёт.

Выполнение работы

1. Подготовка окружения и проверка версий
<img width="579" height="92" alt="image" src="https://github.com/user-attachments/assets/0e3ee62d-d918-4e97-b7a6-9b27ed107363" />

2. Структура проекта и модуль Go
<img width="297" height="144" alt="image" src="https://github.com/user-attachments/assets/ada84a31-212b-4f3e-a322-ecc011e0f955" />

3. Минимальный HTTP-сервер (первая версия)
После создания структуры проекта была написана первая версия HTTP-сервера
<img width="692" height="698" alt="image" src="https://github.com/user-attachments/assets/ce7b4dd8-097c-4f99-8bf3-df6729ed6d3c" />
4. Подключение внешней зависимости и доработка /user
Затем был установлен пакет для генерации UUID и заменен temp у пользователя
5. Запуск сервера и быстрая проверка
<img width="1857" height="1031" alt="image" src="https://github.com/user-attachments/assets/d53ea7d8-a03a-456a-8bb7-09c2ac30eda2" />

6. Сборка бинарника и повторная проверка
Был собран .exe файл, и после сделана его проверка
<img width="1854" height="676" alt="image" src="https://github.com/user-attachments/assets/79d5cc3d-9c0c-45fb-94eb-89b5b16f36ff" />
7. Код-стайл и базовые проверки
Написанный код был проверен стандартными инструментами Go
<img width="407" height="54" alt="image" src="https://github.com/user-attachments/assets/7f54cbf6-c36e-416b-bfcd-07d8cdf39086" />

8. Конфигурация через переменные окружения
Затем был отредактирован код, а именно добавлена переменная окружения APP_PORT,
А так же добавлен новая страница health с выводом состояния здоровья и времени
<img width="1858" height="757" alt="image" src="https://github.com/user-attachments/assets/0fe4fe6a-2564-4763-aaa7-6279effb3317" />

