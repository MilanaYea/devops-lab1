# Отчёт по 1 лабораторной работе  


Выполнили:
- Езиева Милана Джамбулатовна
- Борисюк Евгений Геннадьевич
- Муравьев Матвей Сергеевич


## Ход работы
### 1) Установка ngnix

1. Установили через Homebrew

    ```brew install ngnix```

2. Запустили 

    ```brew services start nginx```

3. Проверили что работает 

    Открыли в браузере http://localhost:8080 
![alt text](<images2/Welcome to ngnix.png>)

### 2) Создание "Пет проектов"

1. Создали папку для лабораторной, в ней две папки для проектов и папку для общих картинок

2. Создали HTML страницы
- page 1
    ```
    <html>
    <head>
    <meta charset="UTF-8">
    <title>Страница 1</title>
    </head>
    <body>
    <h1>Первый пет проект</h1>
    <p>
    Страничка для первого проекта</p>

    <img src="/images/cat1.jpg" alt="Котик" width="300">
    <img src="/images/cat2.jpg" alt="Котик" width="240">
    
    </body>
    </html>
    ```
- page 2
    ```
        <html>
    <head>
    <meta charset="UTF-8">
    <title>Страница 2</title>
    </head>
    <body>
    <h1>второй пет проект</h1>
    <p>
    Страничка для второго проекта</p>

    <img src="/images/cat1.jpg" alt="Котик" width="300">
    <img src="/images/cat2.jpg" alt="Котик" width="240">

    </body>
    </html>
    ```

### 3) Настройка hosts
1. Открыли /etc/hosts

    ```sudo nano /etc/hosts```   

2. Добавили строки
    ``` 
        127.0.0.1 page1.local
        127.0.0.1 page2.local
    ```
Чтобы браузер видел локальные домены

### 4) Настройка в ngnix.conf переадресации
1. ![alt text](<images2/Переадресация1.png>)


### 5) Создание самоподписанных сертификатов
1. Использовали для этого openssl

    ```openssl req -new -x509 -keyout page1.key -out page1.crt -days 10```

    ![alt text](<images2/Сертификат для page 1.png>)

    Аналогично сделали для page2

### 6) Настройка ngnix для HTTPS
1.![alt text](<images2/HTTPS.png>)
alias для использования общей папки с картинками для обоих проектов

### 7) Перезапуск ngnix
1. Проверили 

    ```ngnix -t```

2. Перезагрузили
    ```brew services restart ngnix```

### 8) Проверка работы
1. Открыли браузер
    ```
    http://page1.local:8080
    http://page2.local:8080
    ```
2. Видим что происходит редирект на HTTPS
    ![alt text](<images2/Переадресация.png>)

    ![alt text](<images2/Переадресация для 2 стр.png>)

    ![alt text](<images2/page1.png>)

    ![alt text](<images2/page2.png>)
    
    При открытии страницы браузер ругается на самоподписаные сертификаты, тк он не может проверить их подлинность 
    ![alt text](<images2/Браузер ругается на сертификат.png>)

## Результаты
- Созданы два проекта с HTML-страницами
- Настроен nginx с поддержкой HTTPS
- HTTP -> HTTPS редирект
- Использован alias
