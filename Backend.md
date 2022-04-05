## About backend
# Insomnia routes
All the routes are available on insomnia [here](https://github.com/ES2-UFPI/Fashion-Shop/tree/dev/backend/insomnia%20routes)

### The backend was created using three main routes:
> /auth 

> /app

_Needs the header Authorization: token_

> /admin

_Needs the header Authorization: token_

And those routes have subroutes

### /auth 
That route was: 
> /auth/longin <kbd>post</kbd>
```json
  {
  "email": "String",
  "pwd": "String"
  }
  ```
and return
```json
  {
  "token": "String",
  }
  ```
> /auth/singIn <kbd>post</kbd>
```json
  {
  "email": "String",
  "pwd": "String",
  "name": "String"
  }
  ```
  and return
  
  ```json
  {
  "token": "String",
  }
  ``` 


## /app

### /products 

>/app/products <kbd> get </kbd> 
```json
  {
  "name": "String",
  "description": "String",
  "img": ["String"],
  "sex": "String" | "man","fem",
  "sizes": ["String"] | "pp", "p", "m", "g", "gg",
  "colors": ["String"] | "blue", "green", "gray"
  }
  ```