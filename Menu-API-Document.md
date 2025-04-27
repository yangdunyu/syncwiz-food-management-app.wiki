# Get Menu
- **API Discription**: Get menu information include its recipes
- **Authentication Required**: Yes
- **URL**: `/api/menu?menu_id=`
- **HTTP Method**: GET
- **Request Body**: N
- **Response**:
  - **200 OK**:
    ```json
    {
        "_id": "663568ca9e4095db94cd5834",
        "menu_name": "18 April, 2024",
        "recipes": [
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
          }
        ],
        "user_id": "663568c99e4095db94cd57f4",
        "__v": 0
    }
  
    ```

  - **400 Bad Request**:
    - `{"message": "Menu ID and User ID are required."}`
  - **404 Not Found**:
    - `{"message": "Menu not found."}`
  - **500 Internal Server Error**:
    - `{"message": "Internal server error"}`

# Get All Menus
- **API Description**: Retrieve all menus for the user including recipes in each menu
- **Authentication Required**: Yes
- **URL**: `/api/menus/all`
- **HTTP Method**: GET
- **Request Body**: N
- **Response**:
  - **200 OK**:
    ```json
    [
      {
        "_id": "663568ca9e4095db94cd5834",
        "menu_name": "18 April, 2024",
        "recipes": [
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
          }
        ],
        "user_id": "663568c99e4095db94cd57f4",
        "__v": 0
      }
    ]
    ```
  - **400 Bad Request**:
    - `{"message": "User ID is required."}`
  - **500 Internal Server Error**:
    - `{"message": "Internal server error"}`

# Create Menu
- **API Description**: Create a new menu with specified recipes
- **Authentication Required**: Yes
- **URL**: `/api/menu`
- **HTTP Method**: POST
- **Request Body**: 
  ```json
  {
    "menu_name": "25 April 2024",
    "recipe_id_list": ["6634aac23dcd790e08d6d7d3"]
  }
  ```
- **Response**:
  - **201 Created**:
    - `{"menu_id": "663564229ebd6242987599cc", "message": "Menu created successfully"}`
  - **400 Bad Request**:
    - `{"message": "User ID is required."}`
  - **500 Internal Server Error**:
    - `{"message": "Internal server error"}`

# Update Menu
- **API Description**: Update an existing menu with new information or recipes
- **Authentication Required**: Yes
- **URL**: `/api/menu`
- **HTTP Method**: PUT
- **Request Body**: 
  ```json
  {
    "menu_id": "6634aac23dcd790e08d6d7dd",
    "menu_name": "25 April 2024",
    "recipe_id_list": ["6634aac23dcd790e08d6d7d3"]
  }
  ```
- **Response**:
  - **200 OK**:
    - `{"message": "Menu updated successfully"}`
  - **400 Bad Request**:
    - `{"message": "User ID, Menu ID, menu name, and a non-empty list of recipe IDs are required."}`
  - **404 Not Found**:
    - `{"message": "Menu not found or does not belong to the user."}`
  - **500 Internal Server Error**:
    -  `{"message": "Internal server error"}`

# Delete Menu

- **API Description**: Delete a specific menu by ID
- **Authentication Required**: Yes
- **URL**: `/api/menu?menu_id=`
- **HTTP Method**: DELETE
- **Request Body**: N
- **Response**:
  - **200 OK**:
    - `{"message": "Menu deleted successfully"}`
  - **400 Bad Request**:
    - `{"message": "Menu ID is required."}`
  - **404 Not Found**:
    - `{"message": "Menu not found or does not belong to the user."}`
  - **500 Internal Server Error**:
    -  `{"message": "Internal server error"}`