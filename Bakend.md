## About backend
The backend was created using three main routes:
> /auth 

> /app

_Needs the header Authorization: token_

> /admin

_Needs the header Authorization: token_

And those routes have subroutes

### /auth 
That route was: 
> /auth/longin 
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
> /auth/singIn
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