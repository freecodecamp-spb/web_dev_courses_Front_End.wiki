Директивы в Angular позволяют создавать новые элементы разметки HTML и заметно упрощают и очищают код страницы.

Откройте **/public/js/app.js**  
В конце файла вы заметите раздел с директивами. Они выглядят так:  

```
webCourses.directive('card', function() {  
     return {  
        templateUrl: 'templates/card.html'  
    }  
});
```

Давайте рассмотрим подробнее:
`'card'` — это имя нашей директивы, оно же будет являться элементом(тэгом) HTML: `<card></card>`  
`templateUrl: 'templates/card.html'` — возвращаемый файл из папки **/client/templates**, который описывает содержимое того, на что будет заменен тэг `<card></card>` в процессе компиляции страницы.

К примеру, мы хотим создать директиву на постоянно повторяющийся элемент страницы — название книги и имя ее автора.
В папке **client/components/book/** мы создаем файл **book.html** и записываем туда примерно такое содержание:
```
<div class = "book-block>  
  <h1 class = "book-title">Book Title</h1>
  <h3 class = "book-author">Author</h3>
</div>
```

В конец файла **/client/app.js** мы добавляем директиву `book`: 
```
webCourses.directive('book', function() {  
     return {  
        templateUrl: 'templates/book.html'  
    }  
});
```

Таким образом, при компиляции страницы Angular заменит тэг `<book></book>` на содержимое файла **book.html**

(Обратите внимание) Gulp сам перенесет файлы в соответствующие папки/подпапки. Папка /public только для автоматической компиляции

