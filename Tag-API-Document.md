### Get Tag Information
- **URL** :  `/tag`
- **HTTP Method**: GET
- **Description**: Retrieve details of a specific tag by its id.
- Parameters: `/tag?_id=`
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
  "tag_name": "Example tag"
}
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **404 Not Found**: 
    - Description:   User not found.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get All tag Information
- **URL**: `/tag/all`
- **HTTP Method**: GET
- **Description**: List all tags associated with the authenticated user.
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
	"tag_name": "Example tag"
}, ]
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`


### Search for tags
- **URL** :  `/tag/search`
- **HTTP Method**: GET
- **Description**: Search for tags by name with partial matching.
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
  "tag_name": "Example tag"
}
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get Public tag Information
- **URL**: `/tag/public`
- **HTTP Method**: GET
- **Description**: Retrieve tags marked as public.
- **Authentication Required**: N
- **Request**: 
  - **200 OK**: 
    - Body: 
```json
[ { 
	"tag_name": "Example tag"
}, ]
```

  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`


### Create a New tag
- **URL**: `/tag`
- **HTTP Method**: POST
- **Description**: Create a new tag associated with the user.
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- JSon: 
```json
{
  "tag_name": "New tag"
}
```
- **Request**: 
	- **201 Created**
		- Description: Success
	 - **401 Unauthorized**: 
	    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
	- **500 Internal Server Error**: 
		- Description:   Server internal error, which may be due to database issues or data validation failures
		- Body: `{"err":  "Error message here"}`


### Update a tag
- **URL**: `/tag`
- **HTTP Method**: PUT
- **Description**: Update an existing tag's details.
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- JSon: 
```json
{
  "_id": '6635bb26b31f9ff90a401da1'
  "tag_name": "Example tag"
}
```
- **Request**: 
	- **200 OK**
	- 
	- **404 Not Found**: 
	    - Description:   not found.
	- **401 Unauthorized**: 
	    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
	- **500 Internal Server Error**: 
		- Description:   Server internal error, which may be due to database issues or data validation failures
		- Body: `{"err":  "Error message here"}`


### Delete a tag
- **URL**: `/tag`
- **HTTP Method**: Delete
- **Description**: Delete a specific tag.
- **Authentication Required**: Y
```js
headers:  {
	Authorization:  `Bearer ${token}`
}
```
- JSon: 
```json
{
  "_id": '6635bb26b31f9ff90a401da1'
}
```
- **Request**: 
	- **204 OK**
	- **404 Not Found**: 
	    - Description:   not found.
	- **500 Internal Server Error**: 
		- Description:   Server internal error, which may be due to database issues or data validation failures
		- Body: `{"err":  "Error message here"}`