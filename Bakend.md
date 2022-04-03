## About backend
The backend was created using three main routes:
> /auth 

> /app

> /admin

And those routes has subroutes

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
  "pwd": "String"
  }
  ```
  and return
  
  ```json
  {
  "token": "String",
  }
  ``` 