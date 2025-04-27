
Database Name: food-management

![erd](https://github.com/yangdunyu/syncwiz-food-management-app/blob/main/image/erd.jpeg)

(\*) : required
### user : 
- user_name : unique
- password: should be encrypted
- email : unique, must validate format

### shopping-list :
- amount : can't be negative

### food :
- amount : can't be negative
- low_stock : can't be negative and default is 0
- price : can't be negative
- calory_per_100 : can't be negative

### recipe_category :
- category_type : only "Course", "Cuisine", "Dietary", "Main Ingredient", "Flavor" 

### recipe :
- ingredients. amount : can't be negative
- season : only "Spring", "Summer", "Autumn", "Winter"
- cook_time : can't be negative
- rating : 0-5
- likes : can't be negative and default is 0
- favorite : default is false
- nutritions.calories:  can't be negative
- nutritions.fat : can't be negative