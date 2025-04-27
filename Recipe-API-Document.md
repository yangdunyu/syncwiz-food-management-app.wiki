### Get All Recipe Information
- **URL**: `/recipe/all`
- **HTTP Method**: GET
- **Description**: Retrieves all recipes associated with the authenticated user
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
		"nutritions": {
			"calories": 231,
			"fat": 9
		},
		"_id": "663568ca9e4095db94cd582a",
		"recipe_name": "Banana Bread",
		"ingredients": [
			{
				"food_id": {
					"_id": "663568ca9e4095db94cd5804",
					"food_name": "Flour",
					"category": "663568c99e4095db94cd57fd",
					"amount": 1,
					"unit": "kg",
					"low_stock": 5,
					"image": "Flour.jpg",
					"production_date": "2024-05-03T22:44:25.998Z",
					"best_before": "2025-05-03T22:44:25.998Z",
					"shops": [
						"663568c99e4095db94cd57f9"
					],
					"price": 2.99,
					"calory_per_100": 350,
					"user_id": "663568c99e4095db94cd57f4",
					"__v": 0
				}
				"amount": 480,
				"notes": "all-purpose flour",
				"_id": "663568ca9e4095db94cd582b"
			}
		],
		"categories": [
			{
				"_id": "663568ca9e4095db94cd5813",
				"category_name": "Breakfast",
				"category_type": "Course",
				"user_id": "663568c99e4095db94cd57f4",
				"__v": 0
			}
		],
		"tags": [
			{
				"_id": "663568ca9e4095db94cd5822",
				"tag_name": "Quick",
				"user_id": "663568c99e4095db94cd57f4",
				"__v": 0
			}
		],
		"season": "Winter",
		"directions": "Preheat the oven to 350 degrees F (175 degrees C).",
		"cook_time": 75,
		"source": "allrecipes.com",
		"rating": 5,
		"likes": 100,
		"image": "https://imagesvc.meredithcorp.io/v3/mm/image?url=",
		"description": "This banana bread recipe makes an incredibly moist",
		"favorite": true,
		"user_id": "663568c99e4095db94cd57f4",
		"__v": 0
  },
]
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get Public Recipe Information
- **URL**: `/recipe/public`
- **HTTP Method**: GET
- **Description**: Retrieves all recipes that are marked as public
- **Authentication Required**: N
- **Request**: 
  - **200 OK**: 
    - Body: 
```json
[
  {
		"nutritions": {
			"calories": 231,
			"fat": 9
		},
		"_id": "663568ca9e4095db94cd582a",
		"recipe_name": "Banana Bread",
		"ingredients": [
			{
				"food_id": {
					"_id": "663568ca9e4095db94cd5804",
					"food_name": "Flour",
					"category": "663568c99e4095db94cd57fd",
					"amount": 1,
					"unit": "kg",
					"low_stock": 5,
					"image": "Flour.jpg",
					"production_date": "2024-05-03T22:44:25.998Z",
					"best_before": "2025-05-03T22:44:25.998Z",
					"shops": [
						"663568c99e4095db94cd57f9"
					],
					"price": 2.99,
					"calory_per_100": 350,
					"user_id": "663568c99e4095db94cd57f4",
					"__v": 0
				}
				"amount": 480,
				"notes": "all-purpose flour",
				"_id": "663568ca9e4095db94cd582b"
			}
		],
		"categories": [
			{
				"_id": "663568ca9e4095db94cd5813",
				"category_name": "Breakfast",
				"category_type": "Course",
				"user_id": "663568c99e4095db94cd57f4",
				"__v": 0
			}
		],
		"tags": [
			{
				"_id": "663568ca9e4095db94cd5822",
				"tag_name": "Quick",
				"user_id": "663568c99e4095db94cd57f4",
				"__v": 0
			}
		],
		"season": "Winter",
		"directions": "Preheat the oven to 350 degrees F (175 degrees C).",
		"cook_time": 75,
		"source": "allrecipes.com",
		"rating": 5,
		"likes": 100,
		"image": "https://imagesvc.meredithcorp.io/v3/mm/image?url=",
		"description": "This banana bread recipe makes an incredibly moist",
		"favorite": true,
		"user_id": "663568c99e4095db94cd57f4",
		"__v": 0
  },
]
```

  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get weekly Recipe Information
- **URL**: `/recipe/weekly`
- **HTTP Method**: GET
- **Description**: Suggests 7 recipes for the week from the authenticated user's recipe collection. If fewer than 7 recipes are available, all will be returned.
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
		"nutritions": {
			"calories": 231,
			"fat": 9
		},
		"_id": "663568ca9e4095db94cd582a",
		"recipe_name": "Banana Bread",
		"ingredients": [
			{
				"food_id": {
					"_id": "663568ca9e4095db94cd5804",
					"food_name": "Flour",
					"category": "663568c99e4095db94cd57fd",
					"amount": 1,
					"unit": "kg",
					"low_stock": 5,
					"image": "Flour.jpg",
					"production_date": "2024-05-03T22:44:25.998Z",
					"best_before": "2025-05-03T22:44:25.998Z",
					"shops": [
						"663568c99e4095db94cd57f9"
					],
					"price": 2.99,
					"calory_per_100": 350,
					"user_id": "663568c99e4095db94cd57f4",
					"__v": 0
				}
				"amount": 480,
				"notes": "all-purpose flour",
				"_id": "663568ca9e4095db94cd582b"
			}
		],
		"categories": [
			{
				"_id": "663568ca9e4095db94cd5813",
				"category_name": "Breakfast",
				"category_type": "Course",
				"user_id": "663568c99e4095db94cd57f4",
				"__v": 0
			}
		],
		"tags": [
			{
				"_id": "663568ca9e4095db94cd5822",
				"tag_name": "Quick",
				"user_id": "663568c99e4095db94cd57f4",
				"__v": 0
			}
		],
		"season": "Winter",
		"directions": "Preheat the oven to 350 degrees F (175 degrees C).",
		"cook_time": 75,
		"source": "allrecipes.com",
		"rating": 5,
		"likes": 100,
		"image": "https://imagesvc.meredithcorp.io/v3/mm/image?url=",
		"description": "This banana bread recipe makes an incredibly moist",
		"favorite": true,
		"user_id": "663568c99e4095db94cd57f4",
		"__v": 0
  },
]
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get Top 10 Recipe
- **URL**: `/recipe/top10`
- **HTTP Method**: GET
- **Description**: Retrieves the top 10 recipes based on likes
- **Authentication Required**: N
- **Request**: 
  - **200 OK**: 
    - Body: 
```json
[
  {
		"nutritions": {
			"calories": 231,
			"fat": 9
		},
		"_id": "663568ca9e4095db94cd582a",
		"recipe_name": "Banana Bread",
		"ingredients": [
			{
				"food_id": {
					"_id": "663568ca9e4095db94cd5804",
					"food_name": "Flour",
					"category": "663568c99e4095db94cd57fd",
					"amount": 1,
					"unit": "kg",
					"low_stock": 5,
					"image": "Flour.jpg",
					"production_date": "2024-05-03T22:44:25.998Z",
					"best_before": "2025-05-03T22:44:25.998Z",
					"shops": [
						"663568c99e4095db94cd57f9"
					],
					"price": 2.99,
					"calory_per_100": 350,
					"user_id": "663568c99e4095db94cd57f4",
					"__v": 0
				}
				"amount": 480,
				"notes": "all-purpose flour",
				"_id": "663568ca9e4095db94cd582b"
			}
		],
		"categories": [
			{
				"_id": "663568ca9e4095db94cd5813",
				"category_name": "Breakfast",
				"category_type": "Course",
				"user_id": "663568c99e4095db94cd57f4",
				"__v": 0
			}
		],
		"tags": [
			{
				"_id": "663568ca9e4095db94cd5822",
				"tag_name": "Quick",
				"user_id": "663568c99e4095db94cd57f4",
				"__v": 0
			}
		],
		"season": "Winter",
		"directions": "Preheat the oven to 350 degrees F (175 degrees C).",
		"cook_time": 75,
		"source": "allrecipes.com",
		"rating": 5,
		"likes": 100,
		"image": "https://imagesvc.meredithcorp.io/v3/mm/image?url=",
		"description": "This banana bread recipe makes an incredibly moist",
		"favorite": true,
		"user_id": "663568c99e4095db94cd57f4",
		"__v": 0
  },
]
```

  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get Recipe By Recipe Category
- **URL**: `/recipe/category`
- **HTTP Method**: GET
- - Parameters: `/recipe/category?category_id=`
- **Description**: Retrieves recipes associated with a specific category ID for the authenticated user.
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
		"nutritions": {
			"calories": 231,
			"fat": 9
		},
		"_id": "663568ca9e4095db94cd582a",
		"recipe_name": "Banana Bread",
		"ingredients": [
			{
				"food_id": {
					"_id": "663568ca9e4095db94cd5804",
					"food_name": "Flour",
					"category": "663568c99e4095db94cd57fd",
					"amount": 1,
					"unit": "kg",
					"low_stock": 5,
					"image": "Flour.jpg",
					"production_date": "2024-05-03T22:44:25.998Z",
					"best_before": "2025-05-03T22:44:25.998Z",
					"shops": [
						"663568c99e4095db94cd57f9"
					],
					"price": 2.99,
					"calory_per_100": 350,
					"user_id": "663568c99e4095db94cd57f4",
					"__v": 0
				}
				"amount": 480,
				"notes": "all-purpose flour",
				"_id": "663568ca9e4095db94cd582b"
			}
		],
		"categories": [
			{
				"_id": "663568ca9e4095db94cd5813",
				"category_name": "Breakfast",
				"category_type": "Course",
				"user_id": "663568c99e4095db94cd57f4",
				"__v": 0
			}
		],
		"tags": [
			{
				"_id": "663568ca9e4095db94cd5822",
				"tag_name": "Quick",
				"user_id": "663568c99e4095db94cd57f4",
				"__v": 0
			}
		],
		"season": "Winter",
		"directions": "Preheat the oven to 350 degrees F (175 degrees C).",
		"cook_time": 75,
		"source": "allrecipes.com",
		"rating": 5,
		"likes": 100,
		"image": "https://imagesvc.meredithcorp.io/v3/mm/image?url=",
		"description": "This banana bread recipe makes an incredibly moist",
		"favorite": true,
		"user_id": "663568c99e4095db94cd57f4",
		"__v": 0
  },
]
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`

### Get Recipe By Tag
- **URL**: `/recipe/tag`
- **HTTP Method**: GET
- - Parameters: `/recipe/tag?tag_id=`
- **Description**: Retrieves recipes associated with a specific tag ID for the authenticated user.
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
		"nutritions": {
			"calories": 231,
			"fat": 9
		},
		"_id": "663568ca9e4095db94cd582a",
		"recipe_name": "Banana Bread",
		"ingredients": [
			{
				"food_id": {
					"_id": "663568ca9e4095db94cd5804",
					"food_name": "Flour",
					"category": "663568c99e4095db94cd57fd",
					"amount": 1,
					"unit": "kg",
					"low_stock": 5,
					"image": "Flour.jpg",
					"production_date": "2024-05-03T22:44:25.998Z",
					"best_before": "2025-05-03T22:44:25.998Z",
					"shops": [
						"663568c99e4095db94cd57f9"
					],
					"price": 2.99,
					"calory_per_100": 350,
					"user_id": "663568c99e4095db94cd57f4",
					"__v": 0
				}
				"amount": 480,
				"notes": "all-purpose flour",
				"_id": "663568ca9e4095db94cd582b"
			}
		],
		"categories": [
			{
				"_id": "663568ca9e4095db94cd5813",
				"category_name": "Breakfast",
				"category_type": "Course",
				"user_id": "663568c99e4095db94cd57f4",
				"__v": 0
			}
		],
		"tags": [
			{
				"_id": "663568ca9e4095db94cd5822",
				"tag_name": "Quick",
				"user_id": "663568c99e4095db94cd57f4",
				"__v": 0
			}
		],
		"season": "Winter",
		"directions": "Preheat the oven to 350 degrees F (175 degrees C).",
		"cook_time": 75,
		"source": "allrecipes.com",
		"rating": 5,
		"likes": 100,
		"image": "https://imagesvc.meredithcorp.io/v3/mm/image?url=",
		"description": "This banana bread recipe makes an incredibly moist",
		"favorite": true,
		"user_id": "663568c99e4095db94cd57f4",
		"__v": 0
  },
]
```

  - **401 Unauthorized**: 
    - Description: User did not provide a valid JWT, or the JWT has expired, preventing the logout operation.
  - **500 Internal Server Error**: 
    - Description: Server internal error, which may be due to database issues or data validation failures
    - Body: `{"err":  "Error message here"}`
### Delete Recipe
URL: /

HTTP Method: DELETE

Description: Deletes a specific recipe.

Authentication Required: Yes

Headers:

```json
{
  "Authorization": "Bearer ${token}"
}
```
Request:

Body:
```json
{
  "_id": "example_id"
}
```
Response:

200 OK:
Body:
```json
{
  "message": "Recipe deleted"
}
```
401 Unauthorized:
Body:
```json
{
  "error": "Unauthorized"
}
```
404 Not Found:
Body:
```json
{
  "error": "Recipe not found"
}
```
500 Internal Server Error:
Body:
```json
{
  "error": "Error message here"
}
```
### Update Recipe
URL: /

HTTP Method: PUT

Description: Updates an existing recipe.

Authentication Required: Yes

Headers:

```json
{
  "Authorization": "Bearer ${token}"
}
```
Request:

Body:
```json
{
  "_id": "example_id",
  "recipe_name": "example_recipe"
  
}
```
Response:

200 OK:
Body:
```json
{
  "_id": "example_id",
  "recipe_name": "example_recipe"
 
}
```
401 Unauthorized:
Body:
```json
{
  "error": "Unauthorized"
}
```
404 Not Found:
Body:
```json
{
  "error": "Recipe not found"
}
```
500 Internal Server Error:
Body:
```json
{
  "error": "Error message here"
}
```
### Get Recipe by ID
URL: /:id

HTTP Method: GET

Description: Retrieves a specific recipe by its ID.

Authentication Required: Yes

Headers:

```json
{
  "Authorization": "Bearer ${token}"
}
```
Response:

200 OK:
Body:
```json
{
  "_id": "example_id",
  "recipe_name": "Banana Bread",
  "nutritions": {
    "calories": 231,
    "fat": 9
  },
  
}
```
401 Unauthorized:
Body:
```json
{
  "error": "Unauthorized"
}
```
404 Not Found:
Body:
```json
{
  "error": "Recipe not found"
}
```
500 Internal Server Error:
Body:
```json
{
  "error": "Error message here"
}
```