


## 🔥 Мінімальний набір (must know)

- `express()` — створення додатку  
- `app.listen()` — запуск сервера  
- `app.get/post/put/delete()` — маршрути  
- `app.use()` — підключення middleware  
- `req / res` — об'єкти запиту та відповіді  
- `next()` — передача керування  
- `res.json()` — JSON відповідь  
- `res.status()` — встановлення статусу  
- `express.json()` — парсинг JSON  
- `express.Router()` — роутери  

---

# 📚 Повний список

## 🔧 Створення сервера

### `express()`
Створює екземпляр Express-додатку.

### `app.listen(port, callback)`
Запускає сервер на вказаному порту.

---

## 🌐 Routing

### `app.get(path, handler)`
Обробка GET-запиту.

### `app.post(path, handler)`
Обробка POST-запиту.

### `app.put(path, handler)`
Повне оновлення ресурсу.

### `app.patch(path, handler)`
Часткове оновлення.

### `app.delete(path, handler)`
Видалення ресурсу.

---

## 🔌 Middleware

### `app.use(middleware)`
Підключає middleware глобально або для шляху.

### `next()`
Передає виконання наступному middleware.

### `next(err)`
Передає помилку в error middleware.

---

## 📦 Built-in middleware

### `express.json()`
Парсить JSON тіло запиту.

### `express.urlencoded({ extended: true })`
Парсить form-data.

### `express.static(path)`
Віддає статичні файли.

---

## 📥 Request (req)

### `req.params`
Параметри маршруту (`/user/:id`)

### `req.query`
Query параметри (`?page=1`)

### `req.body`
Тіло запиту

### `req.headers`
HTTP заголовки

### `req.method`
Метод запиту

### `req.url`
URL запиту

---

## 📤 Response (res)

### `res.send(data)`
Відправляє відповідь

### `res.json(data)`
Відправляє JSON

### `res.status(code)`
Встановлює HTTP статус

### `res.sendStatus(code)`
Встановлює статус + відправляє його

### `res.redirect(url)`
Редирект

### `res.end()`
Завершує відповідь

---

## 🔁 Router

### `express.Router()`
Створює окремий роутер

### `router.get/post/...`
Маршрути всередині роутера

### `app.use('/path', router)`
Підключення роутера

---

## ❗ Error Handling

### Error middleware
```js
(err, req, res, next) => {}