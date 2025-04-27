## User Register
- **URL**: `/sign-up`
- **HTTP Method**: POST
- JSon: 
```json
{
  "user_name":  "your_username",
  "email":  "your_email@example.com",
  "password":  "your_secure_password",
  "phone":  "your_phone_number"
}
```
- **Authentication Required**: N
- **Request**: 
	- **201 Created**
		- Description: Success
	- **500 Internal Server Error**: 
		- Description:   Server internal error, which may be due to database issues or data validation failures
		- Body: `{"err":  "Error message here"}`


## User Sign in
- **URL**: `/sign-in`
- **HTTP Method**: POST
- JSon: 
```json
{
  "user_name":  "your_username",
  "password":  "your_password"
}

```
- **Authentication Required**: N
- **Request**: 
	- **200 OK**
		- Description: Success
		- Body: `{"token":  "jwt_token_here"}`
	- **401 Unauthorized**: 
	    - Description: Username does not exist or the password is incorrect.
	- **500 Internal Server Error**: 
		- Description:  Server internal error, which may be due to database issues or data validation failures
		- Body: `{"err":  "Error message here"}`


## User Sign Out
- **URL**: `/sign-out
- **HTTP Method**: POST
- JSon: N
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- **Request**: 
	- **200 OK**: 
		- Description: User successfully logged out, any tokens with the user's state should be cleared.
	- **401 Unauthorized**: 
	    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.


## Get User Information
- **URL**: `/user`
- **HTTP Method**: GET
- Parameters: `/user?user_name=your_username`
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- **Request**: 
  - **200 OK**: 
    - Description: Return User Information
    - Body: 
```json
{
  "user_name":  "your_username",
  "email":  "your_email@example.com",
  "phone":  "your_phone_number"
}
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **404 Not Found**: 
    - Description:   User not found.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`


## Modify User Information
- **URL**: `/user`
- **HTTP Method**: PUT
- JSon: 
```json
{
  "user_name":  "new_username",
  "email":  "new_email@example.com",
  "password":  "your_new_password",
  "phone":  "your_new_phone_number"
}
```
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- **Request**: 
  - **200 OK**: 
    - Description: Return User New Information
    - Body: 
```json
  "user_name":  "your_username",
  "email":  "your_email@example.com",
  "phone":  "your_phone_number"
```

- **401 Unauthorized**: 
  - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
    -  Body: 无
  - **404 Not Found**: 
    - Description:   User not found.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

