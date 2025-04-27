### Get category Information
- **URL** :  `/recipe-category`
- **HTTP Method**: GET
- **Description**: Retrieves a recipe category by its name.
- Parameters: `/recipe-category?_id=`
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- **Request**: 
  - **200 OK**: 
    - Body: 
```json
{
  "category_name": "Main Dish",
  "category_type": "Course",
  "user_id": "1234567890abcdef"
}
```

  - **401 Unauthoritag**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **404 Not Found**: 
    - Description:   not found.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get category Information By Type
- **URL** :  `/recipe-category/type`
- **HTTP Method**: GET
- **Description**: Retrieves all categories of a specific type.
- Parameters: `/recipe-category/type?category_type= `
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- **Request**: 
  - **200 OK**: 
    - Body: 
```json
[{
  "category_name": "Main Dish",
  "category_type": "Course",
  "user_id": "1234567890abcdef"
},]
```

  - **401 Unauthoritag**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **404 Not Found**: 
    - Description:   not found.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get All Categories
- **URL**: `/recipe-category/all`
- **HTTP Method**: GET
- **Description**: Lists all categories associated with the authenticated user.
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- **Request**: 
  - **200 OK**: 
    - Body: 
```json
[{
  "category_name": "Main Dish",
  "category_type": "Course",
  "user_id": "1234567890abcdef"
},]
```

  - **401 Unauthortag**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`


### Search for Categories
- **URL** :  `/recipe-category/search`
- **HTTP Method**: GET
- **Description**: Searches categories based on a query.
- Parameters: `/search?q=`
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- **Request**: 
  - **200 OK**: 
    - Body: 
```json
[{
  "category_name": "Salad",
  "category_type": "Course",
  "user_id": "1234567890abcdef"
},]
```

  - **401 Unauthoritag*: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get Public Categories Information
- **URL**: `/recipe-category/public`
- **HTTP Method**: GET
- **Description**: Retrieves all categories marked as public.
- **Authentication Required**: N
- **Request**: 
  - **200 OK**: 
    - Body: 
```json
[{
  "category_name": "Salad",
  "category_type": "Course",
  "user_id": "1234567890abcdef"
},]
```

  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`


### Create a New Category
- **URL**: `/recipe-category`
- **HTTP Method**: POST
- **Description**: Creates a new recipe category.
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- JSon: 
```json
{
  "category_name": "Grill",
  "category_type": "Flavor"
}
```
- **Request**: 
	- **201 Created**
		- Description: Success
	- **500 Internal Server Error**: 
		- Description:   Server internal error, which may be due to database issues or data validation failures
		- Body: `{"err":  "Error message here"}`


### Update a Category
- **URL**: `/recipe-category`
- **HTTP Method**: PUT
- **Description**: Updates an existing category.
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- JSon: 
```json
{
  "_id": "6635bb26b31f9ff90a401da1",
  "category_name": "Grill",
  "category_type": "Main Ingredient"
}
```
- **Request**: 
	- **200 OK**
	- **404 Not Found**: 
	    - Description:   not found.
	- **500 Internal Server Error**: 
		- Description:   Server internal error, which may be due to database issues or data validation failures
		- Body: `{"err":  "Error message here"}`


### Delete a Category
- **URL**: `/recipe-category`
- **HTTP Method**: Delete
- **Description**: Delete a specific category.
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- JSon: 
```json
{
  "_id": "6635bb26b31f9ff90a401da1"
}
```
- **Request**: 
	- **204 OK**
	- **404 Not Found**: 
	    - Description:   not found.
	- **500 Internal Server Error**: 
		- Description:   Server internal error, which may be due to database issues or data validation failures
		- Body: `{"err":  "Error message here"}`
