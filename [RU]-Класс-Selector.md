В `bjs` функционал класса `Selector` основан на функции `querySelectorAll` и классе `Array`. Если Вы используете `jQuery` имейте в виду, что некоторые типы селекторов являются расширениями `jQuery`  (см. раздел [[ Ссылки | [RU] Класс Selector#Ссылки ]])

# Использование
```js
let inputs = new bjs.Selector('input');
```
или
```js
let inputs = bjs('input');
```
или если Вы не используете `jQuery`
```js
let inputs = $('input');
```
также создаст экземпляр объекта класса `Selector`

# Ссылки
[Расширения селекторов jQuery](http://api.jquery.com/category/selectors/jquery-selector-extensions/)