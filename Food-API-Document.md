### Get All Foods Information
- **URL**: `/food/all`
- **HTTP Method**: GET
- **Description**: Retrieves all food items associated with the authenticated user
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
[
    {
        "_id": "6635883c72cd26669a4378c9",
        "food_name": "Flour",
        "category": {
            "_id": "6635883c72cd26669a4378c2",
            "category_name": "Grains",
            "user_id": "6635883b72cd26669a4378b9",
            "__v": 0
        },
        "amount": 1,
        "unit": "kg",
        "low_stock": 5,
        "image": "Flour.jpg",
        "production_date": "2024-05-04T00:58:36.235Z",
        "best_before": "2025-05-04T00:58:36.235Z",
        "shops": [
            {
                "_id": "6635883b72cd26669a4378bd",
                "shop_name": "Local Grocery",
                "address": "123 Main St",
                "url": "http://localgrocery.com",
                "phone": 1234567890,
                "user_id": "6635883b72cd26669a4378b9",
                "__v": 0
            }
        ],
        "price": 2.99,
        "calory_per_100": 350,
        "user_id": "6635883b72cd26669a4378b9",
        "__v": 0
    },
]
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`


### Get Public Foods Information
- **URL**: `/food/public`
- **HTTP Method**: GET
- **Description**: Retrieves all food items that are marked as public.
- **Authentication Required**: N
- **Request**: 
  - **200 OK**: 
    - Body: 
```json
[
    {
        "_id": "6635883c72cd26669a4378c9",
        "food_name": "Flour",
        "category": {
            "_id": "6635883c72cd26669a4378c2",
            "category_name": "Grains",
            "user_id": "6635883b72cd26669a4378b9",
            "__v": 0
        },
        "amount": 1,
        "unit": "kg",
        "low_stock": 5,
        "image": "Flour.jpg",
        "production_date": "2024-05-04T00:58:36.235Z",
        "best_before": "2025-05-04T00:58:36.235Z",
        "shops": [
            {
                "_id": "6635883b72cd26669a4378bd",
                "shop_name": "Local Grocery",
                "address": "123 Main St",
                "url": "http://localgrocery.com",
                "phone": 1234567890,
                "user_id": "6635883b72cd26669a4378b9",
                "__v": 0
            }
        ],
        "price": 2.99,
        "calory_per_100": 350,
        "user_id": "6635883b72cd26669a4378b9",
        "__v": 0
    },
]
```

  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`


### Get Low Stock Foods
- **URL**: `/food/low_stock`
- **HTTP Method**: GET
- **Description**: Fetches food items where the actual amount is less than the specified low stock threshold for the authenticated user.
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
[
    {
        "_id": "6635883c72cd26669a4378c9",
        "food_name": "Flour",
        "category": {
            "_id": "6635883c72cd26669a4378c2",
            "category_name": "Grains",
            "user_id": "6635883b72cd26669a4378b9",
            "__v": 0
        },
        "amount": 1,
        "unit": "kg",
        "low_stock": 5,
        "image": "Flour.jpg",
        "production_date": "2024-05-04T00:58:36.235Z",
        "best_before": "2025-05-04T00:58:36.235Z",
        "shops": [
            {
                "_id": "6635883b72cd26669a4378bd",
                "shop_name": "Local Grocery",
                "address": "123 Main St",
                "url": "http://localgrocery.com",
                "phone": 1234567890,
                "user_id": "6635883b72cd26669a4378b9",
                "__v": 0
            }
        ],
        "price": 2.99,
        "calory_per_100": 350,
        "user_id": "6635883b72cd26669a4378b9",
        "__v": 0
    },
]
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get Expired Foods
- **URL**: `/food/expired`
- **HTTP Method**: GET
- **Description**: Retrieves all food items that have passed their `best_before` date for the authenticated user.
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
[
    {
        "_id": "6635883c72cd26669a4378c9",
        "food_name": "Flour",
        "category": {
            "_id": "6635883c72cd26669a4378c2",
            "category_name": "Grains",
            "user_id": "6635883b72cd26669a4378b9",
            "__v": 0
        },
        "amount": 1,
        "unit": "kg",
        "low_stock": 5,
        "image": "Flour.jpg",
        "production_date": "2021-05-04T00:58:36.235Z",
        "best_before": "2022-05-04T00:58:36.235Z",
        "shops": [
            {
                "_id": "6635883b72cd26669a4378bd",
                "shop_name": "Local Grocery",
                "address": "123 Main St",
                "url": "http://localgrocery.com",
                "phone": 1234567890,
                "user_id": "6635883b72cd26669a4378b9",
                "__v": 0
            }
        ],
        "price": 2.99,
        "calory_per_100": 350,
        "user_id": "6635883b72cd26669a4378b9",
        "__v": 0
    },
]
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get Near Expiry Foods
- **URL**: `/food/near_expiry`
- **HTTP Method**: GET
- **Description**: Fetches food items that will expire within the next 7 days for the authenticated user.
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
[
    {
        "_id": "6635883c72cd26669a4378c9",
        "food_name": "Flour",
        "category": {
            "_id": "6635883c72cd26669a4378c2",
            "category_name": "Grains",
            "user_id": "6635883b72cd26669a4378b9",
            "__v": 0
        },
        "amount": 1,
        "unit": "kg",
        "low_stock": 5,
        "image": "Flour.jpg",
        "production_date": "2021-05-04T00:58:36.235Z",
        "best_before": "2025-05-10T00:58:36.235Z",
        "shops": [
            {
                "_id": "6635883b72cd26669a4378bd",
                "shop_name": "Local Grocery",
                "address": "123 Main St",
                "url": "http://localgrocery.com",
                "phone": 1234567890,
                "user_id": "6635883b72cd26669a4378b9",
                "__v": 0
            }
        ],
        "price": 2.99,
        "calory_per_100": 350,
        "user_id": "6635883b72cd26669a4378b9",
        "__v": 0
    },
]
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get Foods By Category
- **URL**: `/food/category`
- **HTTP Method**: GET
- **Description**: retrieves all food items belonging to a specified category.
- Parameters: `/food/category?category_id=`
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
[
    {
        "_id": "6635883c72cd26669a4378c9",
        "food_name": "Flour",
        "category": {
            "_id": "6635883c72cd26669a4378c2",
            "category_name": "Grains",
            "user_id": "6635883b72cd26669a4378b9",
            "__v": 0
        },
        "amount": 1,
        "unit": "kg",
        "low_stock": 5,
        "image": "Flour.jpg",
        "production_date": "2021-05-04T00:58:36.235Z",
        "best_before": "2025-05-10T00:58:36.235Z",
        "shops": [
            {
                "_id": "6635883b72cd26669a4378bd",
                "shop_name": "Local Grocery",
                "address": "123 Main St",
                "url": "http://localgrocery.com",
                "phone": 1234567890,
                "user_id": "6635883b72cd26669a4378b9",
                "__v": 0
            }
        ],
        "price": 2.99,
        "calory_per_100": 350,
        "user_id": "6635883b72cd26669a4378b9",
        "__v": 0
    },
]
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}

### Get Food Counts by Category
- **URL**: `/food/category_count`
- **HTTP Method**: GET
- **Description**: retrieves all food items belonging to a specified category.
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
	"Grains": 1,
	"Seasonings": 3,
	"Dairy": 1,
	"Eggs": 1,
	"Fruit": 1
}
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}



### Delete Expired Foods
**URL:** `/food/expired`

**HTTP Method:** `DELETE`

**Description:** Deletes all food items that have passed their best_before date for the authenticated user.

**Authentication Required:** Yes

**Headers:**
- `Authorization: Bearer ${token}`

**Response:**

**200 OK:**
```json
{
    "deletedCount": 3
}
```
401 Unauthorized:

```json
{
    "err": "User did not provide a valid JWT, or the JWT has expired, preventing the operation."
}
```
500 Internal Server Error:

```json

{
    "err": "Error message here"
}
```
### Delete Specific Food
URL: /food/

HTTP Method: DELETE

Description: Deletes a specific food item for the authenticated user.

Authentication Required: Yes

Headers:

Authorization: Bearer ${token}
Request Body:

```json
{
    "foodId": "6635883c72cd26669a4378c9"
}
```
Response:

200 OK:

```json
{
    "deletedCount": 1
}
```
401 Unauthorized:

```json
{
    "err": "User did not provide a valid JWT, or the JWT has expired, preventing the operation."
}
```
500 Internal Server Error:

```json
{
    "err": "Error message here"
}
```

### Add New Food
**URL:** `/food/`

**HTTP Method:** `POST`

**Description:** Adds a new food item for the authenticated user.

**Authentication Required:** Yes

**Headers:**
- `Authorization: Bearer ${token}`

**Request Body:**
```json
{
    "food_name": "Flour",
    "category": "6635883c72cd26669a4378c2",
    "amount": 1,
    "unit": "kg",
    "low_stock": 5,
    "image": "Flour.jpg",
    "production_date": "2024-05-04T00:58:36.235Z",
    "best_before": "2025-05-04T00:58:36.235Z",
    "shops": [
        "6635883b72cd26669a4378bd"
    ],
    "price": 2.99,
    "calory_per_100": 350
}
```
Response:

201 Created:

```json
[
    {
        "_id": "6635883c72cd26669a4378c9",
        "food_name": "Flour",
        "category": {
            "_id": "6635883c72cd26669a4378c2",
            "category_name": "Grains",
            "user_id": "6635883b72cd26669a4378b9",
            "__v": 0
        },
        "amount": 1,
        "unit": "kg",
        "low_stock": 5,
        "image": "Flour.jpg",
        "production_date": "2024-05-04T00:58:36.235Z",
        "best_before": "2025-05-04T00:58:36.235Z",
        "shops": [
            {
                "_id": "6635883b72cd26669a4378bd",
                "shop_name": "Local Grocery",
                "address": "123 Main St",
                "url": "http://localgrocery.com",
                "phone": 1234567890,
                "user_id": "6635883b72cd26669a4378b9",
                "__v": 0
            }
        ],
        "price": 2.99,
        "calory_per_100": 350,
        "user_id": "6635883b72cd26669a4378b9",
        "__v": 0
    }
]
```
401 Unauthorized:

json
{
    "err": "User did not provide a valid JWT, or the JWT has expired, preventing the operation."
}
500 Internal Server Error:

```json
{
    "err": "Error message here"
}
```
### Update Food
URL: /food/

HTTP Method: PUT

Description: Updates a specific food item for the authenticated user.

Authentication Required: Yes

Headers:

Authorization: Bearer ${token}
Request Query:

foodId: ID of the food item to update.
Request Body:

```json
{
    "food_name": "Whole Wheat Flour",
    "amount": 2,
    "unit": "kg",
    "low_stock": 3
}
```
Response:

200 OK:

```json
{
    "_id": "6635883c72cd26669a4378c9",
    "food_name": "Whole Wheat Flour",
    "category": {
        "_id": "6635883c72cd26669a4378c2",
        "category_name": "Grains",
        "user_id": "6635883b72cd26669a4378b9",
        "__v": 0
    },
    "amount": 2,
    "unit": "kg",
    "low_stock": 3,
    "image": "Flour.jpg",
    "production_date": "2024-05-04T00:58:36.235Z",
    "best_before": "2025-05-04T00:58:36.235Z",
    "shops": [
        {
            "_id": "6635883b72cd26669a4378bd",
            "shop_name": "Local Grocery",
            "address": "123 Main St",
            "url": "http://localgrocery.com",
            "phone": 1234567890,
            "user_id": "6635883b72cd26669a4378b9",
            "__v": 0
        }
    ],
    "price": 2.99,
    "calory_per_100": 350,
    "user_id": "6635883b72cd26669a4378b9",
    "__v": 0
}
```
401 Unauthorized:

```json
{
    "err": "User did not provide a valid JWT, or the JWT has expired, preventing the operation."
}
```
404 Not Found:

```json
{
    "err": "Food not found"
}
```
500 Internal Server Error:

```json
{
    "err": "Error message here"
}
```