# Routes

Contains a complete list of all routes for both [backend](#backend-8081) and [frontend](#frontend-8080) servers

## Backend (8081)

### /login?username&password

- if valid user
    - returns {status: 1, auth_key="X"}
- else
    - returns {status: 0}

### /books?store&author&isbn&genre&title&tags

- partial match all except isbn, genre, store name
- returns {array of book objects}
- book object
```js 
{
    book_id: X,
    publisher_id: X,
    title: X,
    author: X,
    isbn: X,
    genre: X,
    final_price: X,
    quantity: X,
    tags: [X]
}
```

### /books/:book_id

```js 
{
    book_id: X,
    publisher_id: X,
    title: X,
    author: X,
    isbn: X,
    genre: X,
    final_price: X,
    quantity: X,
    tags: [X]
}
```

### /user

```js
{
    username: X,
    first_name: X,
    last_name: X,
    address: X,
    email: X,
    phone_number: X,
    gender: X,
    age: X
}
```

### /user/orders

```js
{array of order objects}
```
- order object
```js
{
    order_id: X,
    tracking_number: X,
    title: X,
    quantity: X,
    date: X
}
```

### /user/orders/:order_id/

- order detail page, assume I'm copying the columns word for word

## Frontend (8080)

### /

- landing page

### /account

### /account/orders

### /account/orders/:order_id

### /books

### /books/:book_id

### /cart

### /cart/checkout

### /manage

### /manage/books

### /manage/reports