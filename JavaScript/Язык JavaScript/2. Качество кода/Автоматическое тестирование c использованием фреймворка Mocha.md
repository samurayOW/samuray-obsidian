
Давайте начнём с техники под названием [Behavior Driven Development](https://ru.wikipedia.org/wiki/BDD_(%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5)) или, коротко, BDD.
**BDD – это три в одном: и тесты, и документация, и примеры использования.**

Cпецификация (specification) содержит описания различных способов использования и тесты для них, например:
```javascript
describe("pow", function() {

  it("возводит в степень n", function() {
    assert.equal(pow(2, 3), 8);
  });

});
```

Спецификация состоит из трёх основных блоков:

`describe("заголовок", function() { ... })`
Какую функциональность мы описываем. В нашем случае мы описываем функцию `pow`. Используется для группировки рабочих лошадок – блоков `it`.

`it("описание", function() { ... })`
В первом аргументе блока `it` мы _человеческим языком_ описываем конкретный способ использования функции, а во втором – пишем функцию, которая тестирует данный случай.

`assert.equal(value1, value2)`
Код внутри блока `it`, если функция работает верно, должен выполняться без ошибок.

## [Спецификация в действии](https://learn.javascript.ru/testing-mocha#spetsifikatsiya-v-deystvii)
В этой главе мы будем пользоваться следующими JavaScript-библиотеками для тестов:
- [Mocha](https://mochajs.org/) – основной фреймворк. Он предоставляет общие функции тестирования, такие как `describe` и `it`, а также функцию запуска тестов.
- [Chai](https://chaijs.com) – библиотека, предоставляющая множество функций проверки утверждений. Пока мы будем использовать только `assert.equal`.
- [Sinon](https://sinonjs.org/) – библиотека, позволяющая наблюдать за функциями, эмулировать встроенные функции и многое другое. Нам она пригодится позднее.

```html
<!DOCTYPE html>
<html>
<head>
  <!-- добавим стили mocha для отображения результатов -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/mocha/3.2.0/mocha.css">
  <!-- добавляем сам фреймворк mocha -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/mocha/3.2.0/mocha.js"></script>
  <script>
    // включаем режим тестирования в стиле BDD
    mocha.setup('bdd');
  </script>
  <!-- добавим chai -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/chai/3.5.0/chai.js"></script>
  <script>
    // chai предоставляет большое количество функций. Объявим assert глобально
    let assert = chai.assert;
  </script>
</head>

<body>

  <script>
    function pow(x, n) {
      /* Здесь будет реализация функции, пока пусто */
    }
  </script>

  <!-- скрипт со спецификацией (describe, it...) -->
  <script src="test.js"></script>

  <!-- элемент с id="mocha" будет содержать результаты тестов -->
  <div id="mocha"></div>

  <!-- запускаем тесты! -->
  <script>
    mocha.run();
  </script>
</body>

</html>
```

Условно страницу можно разделить на пять частей:
1. Тег `<head>` содержит сторонние библиотеки и стили для тестов.
2. Тег `<script>` содержит тестируемую функцию, в нашем случае – `pow`.
3. Тесты – в нашем случае внешний скрипт `test.js`, который содержит спецификацию `describe("pow", ...)`, представленную выше.
4. HTML-элемент `<div id="mocha">` будет использован фреймворком Mocha для вывода результатов тестирования.
5. Запуск тестов производится командой `mocha.run()`.

## [Улучшаем спецификацию](https://learn.javascript.ru/testing-mocha#uluchshaem-spetsifikatsiyu)

У нас есть два пути организации тестов:

1. Первый – добавить ещё один `assert` в существующий `it`:
```javascript
describe("pow", function() {

  it("возводит число в степень n", function() {
    assert.equal(pow(2, 3), 8);
    assert.equal(pow(3, 3), 27);
  });

});
```
2. Второй – написать два теста:
```javascript
describe("pow", function() {

  it("2 в степени 3 будет 8", function() {
    assert.equal(pow(2, 3), 8);
  });

  it("3 в степени 3 будет 27", function() {
    assert.equal(pow(3, 3), 27);
  });

});
```

Принципиальная разница в том, что когда один из `assert` выбрасывает ошибку, то выполнение `it` блока тут же прекращается. Таким образом, если первый `assert` выбросит ошибку, результат работы второго `assert` мы уже не узнаем.
Разделять тесты предпочтительнее, так как мы получаем больше информации о том, что конкретно пошло не так.
Помимо этого есть одно хорошее правило, которому стоит следовать: ==***oдин тест проверяет одну вещь.***==

## [Улучшаем реализацию](https://learn.javascript.ru/testing-mocha#uluchshaem-realizatsiyu)
```javascript
describe("pow", function() {

  function makeTest(x) {
    let expected = x * x * x;
    it(`${x} в степени 3 будет ${expected}`, function() {
      assert.equal(pow(x, 3), expected);
    });
  }

  for (let x = 1; x <= 5; x++) {
    makeTest(x);
  }

});
```
## [Вложенные блоки describe](https://learn.javascript.ru/testing-mocha#vlozhennye-bloki-describe)
```javascript
describe("pow", function() {

  describe("возводит x в степень 3", function() {

    function makeTest(x) {
      let expected = x * x * x;
      it(`${x} в степени 3 будет ${expected}`, function() {
        assert.equal(pow(x, 3), expected);
      });
    }

    for (let x = 1; x <= 5; x++) {
      makeTest(x);
    }

  });

  // ... другие тесты. Можно писать и describe, и it блоки.
});
```
Мы можем задать `before/after` функции, которые будут выполняться до/после тестов, а также функции `beforeEach/afterEach`, выполняемые до/после _каждого_ `it`.
Например:
```javascript
describe("тест", function() {

  before(() => alert("Тестирование началось – перед тестами"));
  after(() => alert("Тестирование закончилось – после всех тестов"));

  beforeEach(() => alert("Перед тестом – начинаем выполнять тест"));
  afterEach(() => alert("После теста – заканчиваем выполнение теста"));

  it('тест 1', () => alert(1));
  it('тест 2', () => alert(2));

});
```
Другие функции сравнения
Обратите внимание на `assert.isNaN`. Это проверка того, что переданное значение равно `NaN`.
Библиотека [Chai](https://chaijs.com) содержит множество других подобных функций, например:
- `assert.equal(value1, value2)` – проверяет равенство `value1 == value2`.
- `assert.strictEqual(value1, value2)` – проверяет строгое равенство `value1 === value2`.
- `assert.notEqual`, `assert.notStrictEqual` – проверяет неравенство и строгое неравенство соответственно.
- `assert.isTrue(value)` – проверяет, что `value === true`
- `assert.isFalse(value)` – проверяет, что `value === false`
- …с полным списком можно ознакомиться в [документации](https://chaijs.com/api/assert/)