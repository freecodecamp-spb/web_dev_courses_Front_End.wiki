### 0. Добавление курса в базу:
`POST` по адресу `/course/add`
Посылайте форму или JSON с именами полей / ключами согласно Модели курса:  
```
"card.link"
"card.title"
"card.description"
"card.vox.views"
...
```
итд  
Если не заполните или не отправите в теле запроса какие-нибудь значение, то база заполнит их дефолтами

### 1. BACKEND - файл routes/index.js
```
    app.get('/**YOUR_ROUTE_HERE**', function(req, res) {
        MODEL_NAME.find(function(err, **VARIABLE**) {
        if (err) res.send(err);
            res.json(**VARIABLE**);
        });
    });
```

### 2. FRONTEND - файл publuc/js/app.js
**Внутри контроллера**:
```
    $scope.DATA = [];
    $http.get(YOUR_ROUTE_HERE)
        .success(function(VARIABLE) {
            $scope.DATA = VARIABLE;
        })
        .error(function(VARIABLE) {
            console.log('error' + VARIABLE);
        })
```

### 3. ЛЕГЕНДА

**YOUR_ROUTE_HERE** - маршрут, к примеру `'catalog/get'`  

**MODEL_NAME** - имя модели, которою ищем в базе (смотрим файлы в папке /models. На данный момент есть модели `User` и  `Course`)  
**VARIABLE** - переменная, в которую возвращается json с данными  

**DATA** - переменная в области видимости($scope) контроллера, который будет работать с нужными данными

Не забываем, что контроллеру нужно делегировать $http:  

```
webCourses.controller('YOUR_CONTROLLER_NAME', function($scope, $http) {
  your code goes here
}
```