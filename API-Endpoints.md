Our API is designed to be quick to setup, easy to use, and gives you access to all the resources on our website. This makes it easy to programmatically find recipes, cuisines, and ingredients. Our API was documented using Apiary and will be implemented in the future.

## Examples
### To search through all content we offer use:

GET http://boilerpl8.me/api/search?query=&limit=

Sample Response:  
200  
HEADERS  
Content-Type:application/json  
BODY  
```
{
  "results": [
    {
      "image": "http://cdn.foodfacts.com/images/products/",
      "link": "/ingredients/129056",
      "title": "Aloha Vinegar, Apple Cider",
      "type": "Ingredient"
    },
    {
      "image": "https://spoonacular.com/recipeImages/turkey-apple-swedish-meatballs-286238.jpeg",
      "link": "/recipes/282",
      "title": "Turkey-Apple Swedish Meatballs",
      "type": "Recipe"
    },
    {
      "image": "https://spoonacular.com/recipeImages/spanish-pork-with-apple-citrus-salsa-82349.jpg",
      "link": "/recipes/1561",
      "title": "Spanish Pork with Apple-Citrus Salsa",
      "type": "Recipe"
    },
    {
      "image": "https://spoonacular.com/recipeImages/spanish-pork-with-apple-citrus-salsa-708221.jpg",
      "link": "/recipes/1562",
      "title": "Spanish Pork with Apple-Citrus Salsa",
      "type": "Recipe"
    },
    {
      "image": "https://spoonacular.com/recipeImages/Curry-Turkey-Salad-with-Apples---Celery-539204.jpg",
      "link": "/recipes/1310",
      "title": "Curry Turkey Salad with Apples & Celery",
      "type": "Recipe"
    }
  ]
}
```

### To query all cuisines offered by Boilerpl8 use:

GET http://boilerpl8.me/api/cuisines

Sample Response:  
200  
HEADERS  
Content-Type:application/json  
BODY  
```
{
    "cuisines": [
        {
            "title": "American",
            "numberOfRecipes": 1,
            "averageNumberOfIngredientsPerRecipe": 5,
            "continent": "North America",
            "averageCalories": 300
        }, {
            "title": "Chinese",
            "numberOfRecipes": 3,
            "averageNumberOfIngredientsPerRecipe": 6,
            "continent": "Asia",
            "averageCalories": 270
        }
    ]
}
```

### To get specific information about a single cuisine use:

GET http://boilerpl8.me/api/cuisines/cuisine_id

Sample Response:  
200  
HEADERS  
Content-Type:application/json  
BODY  
```
{
    "title": "American",
    "numberOfRecipes": 1,
    "averageNumberOfIngredientsPerRecipe": 3,
    "continent": "North America",
    "averageCalories": 300
}
```
### To get information about all recipes use:

GET http://boilerpl8.me/api/recipes

Sample Response:
200  
HEADERS  
Content-Type:application/json  
BODY  
```
{
    "recipes": [
        {
            "title": "GrilledCheese",
            "readyInMinutes": 10,
            "servings": 2,
            "calories": 300,
            "steps": "Heat pan on medium heat. Put cheese between two slices 
             of bread. Cook both sides of the sandwich."
        }, 
        {
            "title": "Pasta",
            "readyInMinutes": 14,
            "servings": 2,
            "calories": 250,
            "steps": "Boil water. Put pasta in the boiling water for 
             14 minutes. Strain and enjoy!"
        }
    ]
}

```
### To get all the information about a specific recipe use:

GET http://boilerpl8.me/api/recipes/recipe_id  


Sample Response:  
200   
HEADERS   
Content-Type:application/json  
BODY  
```
{
    "title": "GrilledCheese",
    "readyInMinutes": 10,
    "servings": 2,
    "calories": 300,
    "steps": "Heat pan on medium heat. Put cheese between two slices of bread. Cook both sides of the sandwich."
}
       
```

### To get information about all ingredients:

GET http://boilerpl8.me/api/ingredients

Sample Response:
200  
HEADERS  
Content-Type:application/json  
BODY    

```
{
    "ingredients": [
        {
            "brand": "Bread Inc", 
            "category": "Bread", 
            "id": 1, 
            "imageURL": "https://static.pexels.com/photos/5802/bread-food-cooking.jpg", 
            "serving_size": "1 slice", 
            "title": "Bread", 
            "total_weight": "3 oz"
        }, 
        {
            "brand": "Orange Inc", 
            "category": "Citrus", 
            "id": 45, 
            "imageURL": "https://static.pexels.com/photos/67867/orange-falling-water-splash-67867.jpeg", 
            "serving_size": "1 orange", 
            "title": "Orange", 
            "total_weight": "10 oz"
        }
    ]
}

```

### To get information about a specific ingredient:  

GET http://boilerpl8.me/api/ingredients/ingredient_id

Sample Response:  
200  
HEADERS  
Content-Type:application/json    
BODY  
```
{
      "brand": "Bread Inc", 
      "category": "Bread", 
      "id": 1, 
      "imageURL": "https://static.pexels.com/photos/5802/bread-food-cooking.jpg", 
      "serving_size": "1 slice", 
      "title": "Bread", 
      "total_weight": "3 oz"
}

```