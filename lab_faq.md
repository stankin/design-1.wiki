## Часто задаваемые вопросы

<details>
<summary>Где посмотреть общий план лабораторных?</summary>

В [общем плане занятий](https://github.com/stankin/design-1/wiki)

</details>
<details>
<summary>Как загрузить IDEF0-диаграмму в свой репозиторий?</summary>
<br>
<p>Есть 2 способа:</p>

<p>Способ 1, который является более верным: загрузить скриншоты всех диаграмм проекта в репозиторий и получить ссылки на них. Если вы умеете делать скриншоты (например, клавишей Print Screen и сохранением на компьютере через программу Paint), но не знаете, как правильно загрузить их, то читайте эту инструкцию, начиная с пункта 6. Правда такой способ является менее эффективным, чем способ создания скриншотов при помощи Ramus'a, описанный ниже.</p>
<p>1) Открыть проект в веб-браузере.</p>
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(1).png?raw=true">
<p>2) Появится вот такая стартовая страница с выбором моделей (в одном проекте Ramus может быть несколько моделей). Выберите нужную вам модель.</p>
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(2).png?raw=true">
<p>3) Откройте модель в развёрнутом виде, чтобы сохранить все картинки диаграмм разом.</p>
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(2.1).png?raw=true">
<p>3) После загрузки появится вот такая страница, сохранив которую сохранятся и все диаграммы в виде картинок. Для этого нужно на пустой области страницы (не на тексте или картинке) нажать правый клик мыши и выбрать «сохранить как», либо сочетание клавиш ctrl+s .</p>
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(3).png?raw=true">
<p>4) В появившемся окне сохранения выбрать любую папку на компьютере, тип файла «Веб-страница полностью» и нажать кнопку «Сохранить».</p>
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(4).png?raw=true">
<p>5) После этих действий на компьютере должны появится html-файл и папка с ресурсами (в этой папке как раз и будут все нужные для отчёта картинки).</p>
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(5.1).png?raw=true">
<p>6) Далее следует загрузить эту папку с ресурсами (или просто картинки) в личный репозиторий на github. Нужно нажать кнопку «Upload files».</p>
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(6).png?raw=true">
<p>7) И загрузить картинки на github (либо перетянуть мышкой на страницу, либо выбрать нужные после нажатия кнопки «choose your files», но учтите, что при втором способе папка не создастся сама и её нужно будет создать вручную).</p>
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(7).png?raw=true">
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(8).png?raw=true">
<p>8) После загрузки не забудьте нажать «Commit changes».</p>
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(9).png?raw=true">
<p>9) У вас должен получится вот такой список. Откройте изображение, ссылку на которое вам нужно получить.</p>
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(11).png?raw=true">
<p>10) В открывшемся окне нажмите на картинку правым кликом и выберите копировать URL картинки (этот процесс можно сделать 1 раз, ведь ссылки на все остальные картинки будут аналогичными и отличаться будут лишь цифрами в ссылке).</p>
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(12).png?raw=true">
11) После этого вставьте полученную ссылку в нужное вам место. Вставляется ссылка в виде:

```
![blah](http://www.plantuml.com/plantuml/proxy?idx=0&src=https://raw.githubusercontent.com/okoff/okoff.github.io/master/oop/lab1/uml-2.txt)
```

<p>Способ 2: загрузить файл проекта (.rsf) в репозиторий </p>
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(7).png?raw=true">
<img src="https://github.com/VarvariucA/VarvariucA.github.io/blob/master/Guide/html%20(10).png?raw=true">

</details>
<details>
<summary>Где можно дополнительно почитать про SADT?</summary>
<br>
Например, в [этой](http://dit.isuct.ru/IVT/BOOKS/CASE/case8/sadt_index.htm) электронной книге

</details>

<details>

<summary>Как вставить картинку ссылкой на текст в формате PlantUML?</summary>
<br>  

[Полная ссылка на текст в репозитории](https://github.com/okoff/okoff.github.io/blob/master/oop/uml-4.txt)

[Сокращенная ссылка на текст в репозитории](https://raw.githubusercontent.com/okoff/okoff.github.io/master/oop/uml-4.txt)

### Исходный текст ссылки на генератор картинки:
```
![blah](http://www.plantuml.com/plantuml/proxy?
idx=0&src=https://raw.githubusercontent.com/okoff/okoff.github.io/master/oop/uml-4.txt)
```
### Результат:

![blah](http://www.plantuml.com/plantuml/proxy?idx=0&src=https://raw.githubusercontent.com/okoff/okoff.github.io/master/oop/uml-4.txt)

</details>





