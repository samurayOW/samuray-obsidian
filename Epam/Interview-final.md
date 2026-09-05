GIT & HTML & CSS Not Started

```
What is a branch in Git and how do you create one?
Can you explain the difference between 'git push' and 'git pull'?
What is semantic? Which semantic HTM tags do you know?
What is the difference between <strong><em> and <b><i> tags?
What is inline style? Can we override it?
How can we center an image in CSS?
What is specificity in CSS?
What is the difference between display: none and visibility: hidden?
What is CSS preprocessor and what is it used for?
What is the importance of accessibility in Front-End development?
```

Супер, ти на старті — давай розберемо кожне з цих питань, простою мовою, як на технічному інтерв’ю.

---

### ✅ **GIT**

**1. What is a branch in Git and how do you create one?**  
🔹 **Branch (гілка)** — це окрема версія проєкту, де ти можеш працювати незалежно від основної (наприклад, `main` або `master`).  
🔹 Створити гілку:

```bash
git checkout -b new-feature
```

(Це створює і одразу переходить на неї)

---

**2. Can you explain the difference between `git push` and `git pull`?**

- `git **push**` — відправляє твої локальні зміни на віддалений репозиторій (GitHub, GitLab тощо).
    
- `git **pull**` — отримує (і зливає) зміни з віддаленого репозиторію в твій локальний.
    

---

### ✅ **HTML**

**3. What is semantic? Which semantic HTML tags do you know?**  
🔹 **Семантичні теги** — це теги, які описують **зміст**, а не вигляд. Вони допомагають читачам, пошуковим системам та screen reader'ам краще розуміти структуру.  
🔹 Приклади:

- `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<aside>`, `<figure>`
    

---

**4. What is the difference between `<strong>`/`<em>` and `<b>`/`<i>`?**

- `<strong>` = важливий текст (семантика!)
    
- `<b>` = просто жирний (візуально)
    
- `<em>` = підкреслення значення, наголос
    
- `<i>` = просто курсив
    

🧠 Порада: завжди віддавай перевагу `<strong>` і `<em>` для доступності.

---

**5. What is inline style? Can we override it?**

- `inline style` — це стилі **прямо в тегу**:
    

```html
<p style="color: red;">Hello</p>
```

- Можна **перезаписати**, але важко, бо у них **високий пріоритет** (specificity).
    
- Щоб їх переписати, можна:
    
    - використати `!important`
        
    - або змінити стиль через JS / не використовувати inline зовсім
        

---

### ✅ **CSS**

**6. How can we center an image in CSS?**  
📌 Залежить від типу розмітки. Ось 2 приклади:

- **Якщо `display: block`:**
    

```css
img {
  display: block;
  margin: 0 auto;
}
```

- **Flexbox:**
    

```css
.parent {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

---

**7. What is specificity in CSS?**  
🔹 Specificity — це **правило пріоритету** стилів. Якщо є конфлікт, стиль з вищою специфічністю перемагає.  
Приклад:

- `div p` → низька специфічність
    
- `.class` → середня
    
- `#id` → висока
    
- `inline style` → ще вища
    
- `!important` → найвища
    

---

**8. What is the difference between `display: none` and `visibility: hidden`?**

|Властивість|Вплив на DOM|Відображення|Займає місце?|
|---|---|---|---|
|`display: none`|приховує|ні|❌ не займає|
|`visibility: hidden`|приховує|ні|✅ займає|

---

**9. What is CSS preprocessor and what is it used for?**  
🔹 CSS препроцесор — це інструмент, що розширює можливості CSS (змінні, вкладення, міксини).  
Найпопулярніші:

- SASS / SCSS
    
- LESS
    
- Stylus
    

Ти пишеш код із фішками, а препроцесор перетворює його в звичайний CSS.

---

**10. What is the importance of accessibility in Front-End development?**  
🔹 Accessibility (доступність) — це про те, щоб **усі користувачі, включно з людьми з інвалідністю**, могли користуватися сайтом.

Чому важливо:

- етика + законодавство
    
- ширше охоплення аудиторії
    
- SEO + UX покращення
    

Інструменти:

- семантична верстка
    
- `alt`-тексти
    
- `aria-*` атрибути
    
- підтримка клавіатури
    

---

JavaScript Not Started

```
Which JS array methods change the original array?
What is the easiest way to convert an array to an object?
What is the difference between var, let and const?
What is a Temporal Dead Zone?
What are the ways to create object in JavaScript?
How do you copy properties from one object to other?
What do you understand by “this” keyword in JavaScript?
What is currying?
What is the difference between regular functions and arrow functions?
What is the difference between "==" and "===" operators?
Explain Implicit Type Coercion in JavaScript.
What are the various statements in error handling?
What is the purpose of Error object?
What are the 3 states of promise?
What is an async function?
What is a prototype? What is the difference between __proto__ and prototype?
What are the advantages of Getters and Setters?
What is an event loop?
What is destructuring assignment (array, object)?
What are the differences between cookie, local storage and session storage?
What are the different ways of adding event listener to an element?
What is the use of stopPropagation method?
What is an event delegation?
```

Вау, ці питання — чудова основа для підготовки до технічного інтерв'ю з JavaScript. Давай розглянемо кожне з них.

---

### ✅ **JavaScript**

**1. Which JS array methods change the original array?**  
Методи, які змінюють оригінальний масив:

- `.push()`
    
- `.pop()`
    
- `.shift()`
    
- `.unshift()`
    
- `.splice()`
    
- `.sort()`
    
- `.reverse()`
    

---

**2. What is the easiest way to convert an array to an object?**  
За допомогою `Object.fromEntries()`:

```js
const arr = [['a', 1], ['b', 2]];
const obj = Object.fromEntries(arr);
console.log(obj); // { a: 1, b: 2 }
```

---

**3. What is the difference between `var`, `let` and `const`?**

- `var` — функціональна або глобальна змінна, не має блочного обсягу (hoisting).
    
- `let` — блочний обсяг, можна змінювати значення.
    
- `const` — блочний обсяг, але не можна переназначити значення після ініціалізації.
    

---

**4. What is a Temporal Dead Zone?**  
**TDZ** — це період між оголошенням змінної (через `let` або `const`) і її фактичною ініціалізацією, коли її значення недоступне:

```js
console.log(a); // ReferenceError
let a = 10;
```

---

**5. What are the ways to create an object in JavaScript?**

- **Літерал об'єкта:**
    

```js
let obj = {};
```

- **Конструктор Object:**
    

```js
let obj = new Object();
```

- **`Object.create()`** — створює новий об'єкт з заданим прототипом:
    

```js
let obj = Object.create(null);
```

---

**6. How do you copy properties from one object to another?**

- **`Object.assign()`** — копіює всі властивості з одного об'єкта в інший:
    

```js
let obj1 = {a: 1};
let obj2 = Object.assign({}, obj1);
```

- **Spread оператор**:
    

```js
let obj2 = {...obj1};
```

---

**7. What do you understand by the “this” keyword in JavaScript?**  
`this` — це контекст виконання функції:

- В глобальному контексті `this` буде вказувати на глобальний об'єкт (в браузері — `window`).
    
- У методах об'єктів `this` вказує на об'єкт, в якому цей метод викликається.
    
- У класах `this` — це екземпляр класу.
    

---

**8. What is currying?**  
**Currying** — це техніка, коли функція приймає аргументи не всі разом, а по черзі, повертаючи нову функцію після кожного аргументу:

```js
const add = x => y => z => x + y + z;
console.log(add(1)(2)(3)); // 6
```

---

**9. What is the difference between regular functions and arrow functions?**

- **Arrow functions** не мають свого `this` — вони використовують `this` з зовнішнього контексту.
    
- **Regular functions** мають власний контекст `this`.
    

---

**10. What is the difference between `==` and `===` operators?**

- `==` — порівнює значення, намагається привести типи до одного виду (type coercion).
    
- `===` — порівнює і значення, і типи, без приведення типів.
    

---

**11. Explain Implicit Type Coercion in JavaScript.**  
**Implicit Type Coercion** — це автоматичне перетворення типів, яке виконується JavaScript, коли порівнюються або виконуються операції з різними типами:

```js
'5' + 1  // "51" (стрічка + число)
'5' - 1  // 4 (стрічка - число)
```

---

**12. What are the various statements in error handling?**

- **`try`** — блок, у якому перевіряється код на наявність помилок.
    
- **`catch`** — обробляє помилку, якщо вона виникає.
    
- **`finally`** — виконується незалежно від того, чи була помилка, чи ні.
    

---

**13. What is the purpose of the `Error` object?**  
`Error` об'єкт використовується для створення помилок у JavaScript:

```js
try {
  throw new Error('Something went wrong!');
} catch (e) {
  console.error(e.message);
}
```

---

**14. What are the 3 states of a promise?**

- **Pending** — обіцянка ще не виконана (не завершена).
    
- **Resolved (Fulfilled)** — обіцянка успішно виконана.
    
- **Rejected** — обіцянка не виконана, сталася помилка.
    

---

**15. What is an async function?**  
**`async`** функція автоматично повертає обіцянку (`Promise`), і дозволяє використовувати **`await`** для асинхронного коду, що спрощує його написання:

```js
async function fetchData() {
  let response = await fetch('url');
  let data = await response.json();
  return data;
}
```

---

**16. What is a prototype? What is the difference between `__proto__` and `prototype`?**

- **Prototype** — це об'єкт, від якого можна успадковувати властивості.
    
- **`__proto__`** — внутрішнє посилання на прототип об'єкта (не слід використовувати прямо).
    
- **`prototype`** — властивість функцій-конструкторів, що визначає прототип для всіх їхніх екземплярів.
    

---

**17. What are the advantages of Getters and Setters?**

- **Encapsulation** — дає можливість контролювати доступ до властивостей об'єкта.
    
- **Логіка** — дозволяє виконувати додаткову логіку при доступі до або зміні значень:
    

```js
class Person {
  constructor(name) {
    this._name = name;
  }
  get name() {
    return this._name;
  }
  set name(value) {
    this._name = value.toUpperCase();
  }
}
```

---

**18. What is an event loop?**  
**Event loop** — це механізм, який дозволяє JavaScript обробляти асинхронні операції (наприклад, setTimeout, Promise) по черзі, після виконання основного коду.

---

**19. What is destructuring assignment (array, object)?**  
**Destructuring** дозволяє витягувати значення з масивів або об'єктів і присвоювати їх змінним:

- Для масиву:
    

```js
let [a, b] = [1, 2];
```

- Для об'єкта:
    

```js
let {name, age} = {name: 'Alice', age: 25};
```

---

**20. What are the differences between cookie, local storage and session storage?**

- **Cookies** — зберігаються на сервері і відправляються з кожним запитом. Мають обмеження за розміром і терміном зберігання.
    
- **Local Storage** — зберігається в браузері, не обмежене часом, має більше місця.
    
- **Session Storage** — зберігається в браузері тільки на час сесії (поки не закрито вікно браузера).
    

---

**21. What are the different ways of adding event listener to an element?**

- **`addEventListener()`** (рекомендований спосіб):
    

```js
element.addEventListener('click', () => { console.log('Clicked!'); });
```

- Через атрибути HTML (не рекомендується):
    

```html
<button onclick="alert('Clicked!')">Click me</button>
```

---

**22. What is the use of `stopPropagation` method?**  
Метод `stopPropagation()` зупиняє подальше поширення події по DOM (не дозволяє передавати подію на батьківські елементи):

```js
button.addEventListener('click', function(event) {
  event.stopPropagation(); // зупинить подію
});
```

---

**23. What is an event delegation?**  
**Event delegation** — це техніка, коли замість того, щоб додавати слухач події до кожного елемента, ти додаєш один слухач на батьківський елемент, і перевіряєш, чи подія відноситься до потрібного елемента:

```js
parentElement.addEventListener('click', function(event) {
  if (event.target && event.target.matches('button.classname')) {
    // обробка події
  }
});
```

---


TypeScript Not Started

```
What are the primitive types in TypeScript?
What’s the difference between unknown, never, and any types?
What is enum type used for?
How to specify optional properties in TypeScript?
What are the TypeScript interfaces?
What are Generics in TypeScript and how are they used?
```

Крутий набір запитань з TypeScript — ідеальний старт! Давай коротко і чітко розберемо кожне:

---

### ✅ **TypeScript**

**1. What are the primitive types in TypeScript?**  
Примітивні типи (такі ж, як у JavaScript):

- `string`
    
- `number`
    
- `boolean`
    
- `null`
    
- `undefined`
    
- `symbol`
    
- `bigint`
    

---

**2. What’s the difference between `unknown`, `never`, and `any` types?**

|Тип|Опис|
|---|---|
|`any`|Відключає перевірку типів (як у JS). Можна робити все, небезпечно.|
|`unknown`|Схожий на `any`, але безпечніший — потрібно перевірити тип перед використанням.|
|`never`|Тип, який **ніколи не трапляється** (наприклад, у функціях, які ніколи не повертаються або викидають помилку).|

```ts
function fail(): never {
  throw new Error("Error!");
}
```

---

**3. What is `enum` type used for?**  
`enum` — перелічення, для зручного представлення набору значень:

```ts
enum Direction {
  Up,
  Down,
  Left,
  Right,
}

let dir: Direction = Direction.Up;
```

Можна також задати свої значення:

```ts
enum Status {
  Success = 200,
  NotFound = 404,
}
```

---

**4. How to specify optional properties in TypeScript?**  
За допомогою `?` перед двокрапкою:

```ts
interface User {
  name: string;
  age?: number; // необов'язкове поле
}
```

---

**5. What are TypeScript interfaces?**  
`interface` описує **форму об’єкта** — які властивості і методи він повинен мати:

```ts
interface Person {
  name: string;
  speak(): void;
}

const p: Person = {
  name: 'Alice',
  speak: () => console.log("Hi"),
};
```

Можна наслідувати інші інтерфейси:

```ts
interface Developer extends Person {
  language: string;
}
```

---

**6. What are Generics in TypeScript and how are they used?**  
**Generics** дозволяють створювати функції, класи чи інтерфейси, які працюють з різними типами, зберігаючи типобезпеку.

```ts
function identity<T>(value: T): T {
  return value;
}

let num = identity<number>(42); // T = number
let str = identity("Hello");    // T = string (виведено автоматично)
```

Можна використовувати generic-и й в інтерфейсах:

```ts
interface Box<T> {
  value: T;
}
```

---


