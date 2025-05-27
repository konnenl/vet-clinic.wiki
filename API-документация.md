# Авторизация

## Sign Up  
`POST /auth/signup`
Request body:
```json
{
  "name": "Анна",
  "surname": "Иванова",
  "email": "user@example.com",
  "password": "securePassword123"
}
```
Успешно:  
201 Created  
```json
{
  "id": 1,
  "token": "JWT_TOKEN"
}
```
Возможные ошибки:  
400 Bad Request - неверный формат запроса, пример ответа
```json
{
  "error": "Validation failed",
  "fields": {
    "email": "must be a valid email address",
    "password": "min lenght is 8"
  }
```
409 Conflict - email уже используется
```json
{
  "error": "Email already in use"
}
```
500 Internal Server Error
```json
{
  "error": "Internal server error"
}
```
  
  
## Sign In  
`POST /auth/signin`   
Request Body:
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```
Успешно:
200 OK  
```json
{
  "id": 1,
  "token": "JWT_TOKEN"
}
```
Возможные ошибки:
400 Bad Request - неверный формат запроса, пример ответа
```json
{
  "error": "Validation failed",
  "fields": {
    "email": "must be a valid email address",
    "password": "min lenght is 8"
  }
```
401 Unauthorized - неверные учетные данные
```json
{
  "error": "Invalid credentials"
}
```
500 Internal Server Error
```json
{
  "error": "Internal server error"
}
```
  
## Logout  
`POST /auth/logout`    
Required header: "Authorization: Bearer $JWT_TOKEN"  
Успешно:
200 OK
```json
{
  "message": "Successfully logged out"
}
```
Возможные ошибки:
401 Unauthorized
```json
{
  "error": "Unauthorized"
}
```

***

# Профиль пользователя

## Get Profile  
`GET /profile`   
Required header: "Authorization: Bearer $JWT_TOKEN"  
Успешно:
200 OK
```json
{
  "email": "user@example.com",
  "phone_number": "+71234567890",
  "name": "Анна",
  "surname": "Иванова",
  "patronymic": "Ивановна",
  "address": "",
  "pets": [
        {
            "id": 2,
            "name": "Хати",
            "gender": "м",
            "type_id": 0,
            "type": "",
            "breed_id": 1,
            "breed": "",
            "registration_date": "2025-05-19",
            "color": "black",
            "weight": 5
        }
    ]
}
```
Возможные ошибки:
401 Unauthorized
```json
{
  "error": "Unauthorized"
}
```
404 Not Found
```json
{
  "error": "User not found"
}
```
500 Internal Server Error
```json
{
  "error": "Internal server error"
}
```

## Update User
`PUT /profile/user`    
Required header: "Authorization: Bearer $JWT_TOKEN"  
Request Body:
```json
{
  "name": "Анна",
  "surname": "Иванова",
  "patronymic": "Сергеевна",
  "email": "new@example.com",
  "phone_number": "+79876543210".
  "address": "ул. Мира 23"
}
```
Успешно:  
200 OK
```json
{
    "message": "User updated successfully",
}
```
Возможные ошибки:  
401 Unauthorized
```json
{
  "error": "Unauthorized"
}
```
400 Bad Request - ошибка валидации
```json
{
  "error": "Validation failed",
  "fields": {
    "email": "must be a valid email address",
    "phone_number": "invalid"
  }
}
```
409 Conflict - email already in use
```json
{
  "error": "Email already in use"
}
```
500 Internal Server Error
```json
{
  "error": "Internal server error"
}
```

## Deactivate Account  
`DELETE /profile`    
Required header: "Authorization: Bearer $JWT_TOKEN"  
Успешно:
200 OK
```json
{
  "message": "User deactivated successfully"
}
```
Возможные ошибки:
401 Unauthorized
```json
{
  "error": "Unauthorized"
}
```
500 Internal Server Error
```json
{
  "error": "Internal server error"
}
```

## Update pet
`PUT /pet/:petID`
Required header: "Authorization: Bearer $JWT_TOKEN"  


# Главные страницы
`GET /main/services`  
Успешно:  
200 OK  
```json
{
  "services": [
        {
            "name": "Стоматология",
            "services": [
                {
                    "id": 1,
                    "name": "Чистка зубов",
                    "price": 700
                },
                {
                    "id": 2,
                    "name": "Удаление зуба",
                    "price": 1000
                }
            ]
        },
        {
            "name": "Хирургия",
            "services": [
                {
                    "id": 3,
                    "name": "Операция на лапу",
                    "price": 3000
                }
            ]
        }
    ]
}
```