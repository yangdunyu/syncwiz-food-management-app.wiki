# Calculate Missing Ingredients
- **API Description**: Calculate and retrieve the deficits of ingredients required for the specified recipes compared to the current stock.
- **Authentication Required**: Yes
- **URL**: `/api/shopping-list/calculate-missing`
- **HTTP Method**: POST
- **Request Body**:
  ```json
  {
    "recipeIds": ["663568ca9e4095db94cd582a", "663568ca9e4095db94cd582b"]
  }
  ```
- **Response**:
  - **200 OK**:
    ```json
    [
      {
        "food_name": "Flour",
        "deficit": 200
      },
      {
        "food_name": "Sugar",
        "deficit": 150
      }
    ]
    ```
  - **400 Bad Request**:
    - `{"message": "Recipe IDs required."}`

  - **500 Internal Server Error**:
    - `{"message": "Internal Server Error"}`
