
### Get Shop Information
- **URL** :  `/shop`
- **HTTP Method**: GET
- **Description**: Retrieve details of a specific shop by its id.
- Parameters: `/shop?_id=`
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
  "shop_name": "Example Shop",
  "address": "123 Example St",
  "url": "http://exampleshop.com",
  "phone": 1234567890
}
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **404 Not Found**: 
    - Description:   User not found.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get All Shop Information
- **URL**: `/shop/all`
- **HTTP Method**: GET
- **Description**: List all shops associated with the authenticated user.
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
[ { 
	"shop_name": "Example Shop", 
	"address": "123 Example St", 
	"url": "http://exampleshop.com", 
	"phone": 1234567890 
}, ]
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`


### Search for Shops
- **URL** :  `/shop/search`
- **HTTP Method**: GET
- **Description**: Search for shops by name with partial matching.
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
{
  "shop_name": "Example Shop",
  "address": "123 Example St",
  "url": "http://exampleshop.com",
  "phone": 1234567890
}
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get Public Shop Information
- **URL**: `/shop/public`
- **HTTP Method**: GET
- **Description**: Retrieve shops marked as public.
- **Authentication Required**: N
- **Request**: 
  - **200 OK**: 
    - Body: 
```json
[ { 
	"shop_name": "Example Shop", 
	"address": "123 Example St", 
	"url": "http://exampleshop.com", 
	"phone": 1234567890 
}, ]
```

  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`


### Create a New Shop
- **URL**: `/shop`
- **HTTP Method**: POST
- **Description**: Create a new shop associated with the user.
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- JSon: 
```json
{
  "shop_name": "New Shop",
  "address": "789 New St",
  "url": "http://newshop.com",
  "phone": 1011121314
}
```
- **Request**: 
	- **201 Created**
		- Description: Success
	- **500 Internal Server Error**: 
		- Description:   Server internal error, which may be due to database issues or data validation failures
		- Body: `{"err":  "Error message here"}`


### Update a Shop
- **URL**: `/shop`
- **HTTP Method**: PUT
- **Description**: Update an existing shop's details.
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- JSon: 
```json
{
  "_id":"6635bb26b31f9ff90a401da1",
  "shop_name": "Example Shop",
  "address": "Updated Address",
  "url": "http://updatedshop.com",
  "phone": 1234567890
}
```
- **Request**: 
	- **200 OK**
	- **404 Not Found**: 
	    - Description:   not found.
	- **500 Internal Server Error**: 
		- Description:   Server internal error, which may be due to database issues or data validation failures
		- Body: `{"err":  "Error message here"}`


### Delete a Shop
- **URL**: `/shop`
- **HTTP Method**: Delete
- **Description**: Delete a specific shop.
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- JSon: 
```json
{
  "_id":"6635bb26b31f9ff90a401da1"
}
```
- **Request**: 
	- **204 OK**
	- **404 Not Found**: 
	    - Description:   not found.
	- **500 Internal Server Error**: 
		- Description:   Server internal error, which may be due to database issues or data validation failures
		- Body: `{"err":  "Error message here"}`