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
  "phone_number": "+79876543210",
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

## Create pet
`POST /profile/pet`
Required header: "Authorization: Bearer $JWT_TOKEN"  
Request body
```json
{
    "name": "Хати",
    "gender": "м",
    "breed_id": 1,
    "color": "brown",
    "weight": 5
}
```
Успешно:    
201 OK    
```json
{
    "id": 1
}
```
Возможные ошибки:  
400 Bad Request  
```json
{
    "error": "Bad request",
}
```
или
```json
{
  "error": "Validation failed",
  "fields": {
    "email": "must be a valid email address",
    "password": "min lenght is 8"
  }
```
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

`GET /profile/pet`
Успешно:  
200 OK  
```json
{
    "types": [
        {
            "name": "Собака",
            "breeds": [
                {
                    "ID": 1,
                    "name": "Овчарка"
                },
                {
                    "ID": 2,
                    "name": "Такса"
                }
            ]
        }
    ]
}
```
Возможные ошибки:  
500 Internal Server Error  
```json
{
  "error": "Internal server error"
}
```

## Update pet
`PUT /profile/pet/petID`    
Required header: "Authorization: Bearer $JWT_TOKEN"  
Request Body:
```json
{
    "name": "Хати",
    "gender": "м",
    "breed_id": 1,
    "color": "brown",
    "weight": 5
}
```
Успешно:
200 OK
```json
{
    "message": "Pet updated successfully",
    "pet_id":  1,
}
```
Возможные ошибки:   

## Deactivate pet
`DELETE /pet/:petID`
Успешно:  
200 OK  
Возможные ошибки:  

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

# Визиты

## Create Visit  
`POST /visit`    
Required header: "Authorization: Bearer $JWT_TOKEN"  
Request Body:  
```json  
{
  "pet_id": 1,
  "datetime": "2025-06-15T14:30:00Z",
  "type": "Осмотр",
  "services": [
    {"id": 1},
    {"id": 2}
  ]
}
```
Успешно:  
200 OK  
```json
{
  "message": "Visit created successfully",
  "visit_id": 5
}
```  
Возможные ошибки:  
400 Bad Request  

```json
{
  "error": "Bad request"
}
```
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

## Get All Visits
`GET /visit`  
Required header: "Authorization: Bearer $JWT_TOKEN"  
Успешно:   
200 OK  
```json
{
  "visits": [
    {
      "pet_id": 1,
      "name": "Хати",
      "visits": [
        {
          "visit_id": 5,
          "datetime": "2025-06-15T14:30:00Z",
          "status": "Запланировано",
          "type": "Осмотр",
          "cost": 0,
          "services": [
            {"id": 1, "name": "Чистка зубов", "price": 700},
            {"id": 2, "name": "Удаление зуба", "price": 1000}
          ]
        }
      ]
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
500 Internal Server Error  
```json
{
  "error": "Internal server error"
}
```