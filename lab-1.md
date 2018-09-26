## Лабораторная №1 - знакомство с основными инструментами и нотациями

### GITHUB - информационная система коллективной разработки программных средств
  - Регистрация на [github.com](https://github.com)
  - Создание личного проекта [<имя>.github.io](https://htmlacademy.ru/blog/99-github-as-hosting)
  - Создание файла readme.md в личном проекте с [бланком отчета о лабораторных работах](https://github.com/okoff/okoff.github.io/blob/master/oop/lab1/README.md)

### RAMUS - программное средство разработки структурно-функциональных моделей
  - Запуск средства проектирования (скачивание архива, распаковка и запуск файла с расширением .cmd) [РАМУС](https://yadi.sk/d/Ulm94fOP3X5RA8)
  - Создание учебной IDEF0-диаграммы "шесть вопросов" [из шаблона](https://github.com/okoff/okoff.github.io/blob/master/oop/lab1/sixq.rsf)
  - Открытие проекта в веб-браузере, получение и сохранение модели в развернутом виде
![none](https://github.com/okoff/okoff.github.io/blob/master/oop/lab1/2018-06-04_18-23-08.png)
  - Выбрав в левом столбце свой проект с моделью "шесть вопросов"
![none](https://github.com/okoff/okoff.github.io/blob/master/oop/lab1/2018-06-04_18-25-20.png)
  - Загрузка модели в [репозиторий личного проекта](https://github.com/okoff/okoff.github.io/tree/master/oop/lab1)
  - Добавление ссылки на модель в файл [readme.md](https://github.com/okoff/okoff.github.io/blob/master/README.md)

### PLANTUML - программное средство автоматической генерации UML-диаграмм
  - Переход на общедоступный ресурс [PLANTUML](http://www.plantuml.com/plantuml/uml/SyfFKj2rKt3CoKnELR1Io4ZDoSa70000)
  - Создание диаграммы классов для диаграммы "шесть вопросов"(Для индивидуального задания вам потребуется заменить в коде аббревиатуры P, M, O, A, I, C на то, что вы придумали и описали в диаграмме IDEF0, [например](https://topenkoff.github.io/image_uml1.PNG))
  - Сохранение [текста](https://github.com/okoff/okoff.github.io/blob/master/oop/lab1/uml-1.txt) и рисунка<br>
![blah](http://www.plantuml.com/plantuml/proxy?idx=0&src=https://raw.githubusercontent.com/okoff/okoff.github.io/master/oop/lab1/uml-1.txt)<br>
[диаграммы классов](https://camo.githubusercontent.com/773a17d688e31681b29681eb0bdd16cb04dc0cd7/687474703a2f2f7777772e706c616e74756d6c2e636f6d2f706c616e74756d6c2f70726f78793f6964783d30267372633d68747470733a2f2f7261772e67697468756275736572636f6e74656e742e636f6d2f6f6b6f66662f6f6b6f66662e6769746875622e696f2f6d61737465722f6f6f702f6c6162312f756d6c2d312e747874)
  - Создание диаграммы прецедентов для диаграммы "шесть вопросов" (Для индивидуального задания вам потребуется заменить значения ?, ?, activity?, module?, person? на то, что вы придумали и описали, [например](https://topenkoff.github.io/image_uml2.PNG) 
***
P0, M0 - не связаны с IDEF0, они должны быть отдельно классифицированы P и M во внятные механизмы, например если используется P="студент", а M="вики-редактор гитхаб", то P0="человек", M0="модуль".
  - Сохранение [текста](https://github.com/okoff/okoff.github.io/blob/master/oop/lab1/uml-2.txt) и рисунка<br>
![blah](http://www.plantuml.com/plantuml/proxy?idx=0&src=https://raw.githubusercontent.com/okoff/okoff.github.io/master/oop/lab1/uml-2.txt)<br>
[диаграммы прецедентов](http://www.plantuml.com/plantuml/png/fSwnJWCn30RWkNuAgnCCbNW01BqodvIDEKfC6rqIdnm7X2ZlZhcZq9qXalFvb-rzKo_QIuOsfJfxyGLzK1RyWCt1X-aet6jyucpqV4fAi1b4-6sLGxQ81LaYoJLzNithZO9lzE-9cLuKbL7IyQGOar3Gn1NMUzqT-eRRcQHnVTp-wBXguTWp_QfRy2zq-Luk7HQmPdfD-cuDXxiTtWotOE-x7C7MtP-jSZ0Qd1zi4-ofnbxo5m00)

### Индивидуальная работа - воплотить в жизнь собственный проект по созданию IDEF0-диаграммы, выполнив его согласно продемонстрированным инструкциям, и получив в личном репозитории отчёт с внедренными неспосредственно на страницу отчета рисунками, полученными в результате выполнения действий:
  - Создание индивидуальной IDEF0-диаграммы, сохранение и загрузка её (c расширением .rsf) в личный репозиторий;
  - Открытие собственного проекта в веб-браузере, получение и сохранение модели в развернутом виде (можно в виде изображения или в формате html);
  - Создание диаграммы классов для индивидуального проекта, сохранение кода в отдельном файле (с расширением .txt) и получившегося изображения;
  - Создание диаграммы прецедентов для индивидуального проекта, сохранение кода в отдельном файле (с расширением .txt) и получившегося изображения;
***
При составлении диаграмм классов и прецедентов стоит обратить внимание на текстовую составляющую, где требуется заменить данные в кавычках, соответствующие символам относящимися к связям в индивидуальных моделях диаграммы IDEF0

>Для включения рисунков в текст вики-страницы можно использовать выражение со ссылкой на адрес файла с изображением:

```
![none](https://github.com/okoff/okoff.github.io/blob/master/oop/lab1/2018-06-04_18-23-08.png)
```

>Для генерации UML-диаграмм на лету можно использовать выражение со ссылкой на адрес файла с текстом:

```
![blah](http://www.plantuml.com/plantuml/proxy?idx=0&src=https://raw.githubusercontent.com/okoff/okoff.github.io/master/oop/lab1/uml-2.txt)
```