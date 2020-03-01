# SERVER SIDE

## 8081/login?username="X"&password="X"

- if valid user
    - returns {status: 1, auth_key="X"}
- else
    - returns {status: 0}

## 8081/books?store_name="X"&author="X"&isbn="X"&genre="X"&title="X"&tags="X"

- partial match all except isbn, genre, store name
- returns {array of book objects}
- book object
```js 
{book_id:"X", publisher_id:"X", title:"X", author:"X", isbn:"X", genre:"X", final_price:"X", quantity:"X", tags:"X"}
```

## 8081/books/book_id

```js 
{book_id:"X", publisher_id:"X", title:"X", author:"X", isbn:"X", genre:"X", final_price:"X", quantity:"X", tags:"X"}
```

## 8081/user?auth_key="X"

```js
{username: X, first_name: X, last_name: X, address: X, email: X, phone_number: X, gender: X, age: X}
```

## 8081/user/order?auth_key="X"

```js
{array of order objects}
```
- order object
```js
{order_id: X, tracking_number: X, title: X, quantity: X, date: X}
```

## 8081/user/order/order_id?auth_key="X"

- order detail page, assume I'm copying the columns word for word

# CLIENTS SIDE