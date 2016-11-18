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

### To get information for a cuisine with a list of related recipes:  

GET http://boilerpl8.me/api/cuisines/cuisine_id/recipes/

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
      "steps": "Heat pan on medium heat. Put cheese between two slices of bread. Cook both sides of the sandwich."
    },
    {
      "title": "GrilledCheese",
      "readyInMinutes": 10,
      "servings": 2,
      "calories": 300,
      "steps": "Heat pan on medium heat. Put cheese between two slices of bread. Cook both sides of the sandwich."
    }
  ],
  "cuisine": {
    "averageCalories": 300,
    "averageNumberOfIngredientsPerRecipe": 5,
    "continent": "North America",
    "id": 1,
    "numberOfRecipes": 1,
    "title": "American"
  }
}
```

### To get information for a recipe, including a list of ingredients and type of cuisine:


GET http://boilerpl8.me/api/recipes/recipe_id/ingredients/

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
            "brand": "Cheese Inc", 
            "category": "Dairy", 
            "id": 89, 
            "imageURL": "http://media.istockphoto.com/photos/cheese-picture-id510168428", 
            "serving_size": "1 slice", 
            "title": "Cheese", 
            "total_weight": "1 oz"
        }, 
    ], 
    "recipe":
        {
            "title": "GrilledCheese",
            "readyInMinutes": 10,
            "servings": 2,
            "calories": 300,
            "steps": "Heat pan on medium heat. Put cheese between two slices of bread. Cook both sides of the sandwich."
        },
    "cuisine": 
        {

        }
}
```

### To get information for a recipe, including a list of ingredient info and type of cuisine:

GET http://boilerpl8.me/api/recipe/recipe_id/ingredientInfo/

Sample Response:  
200  
HEADERS  
Content-Type:application/json    
BODY  
```
{
  "cuisine": {
    "averageCalories": 133.355555555556,
    "averageNumberOfIngredientsPerRecipe": 9.33333333333333,
    "continent": "Europe",
    "id": 59,
    "imageUrl": "https://upload.wikimedia.org/wikipedia/commons/thumb/4/44/Europe_orthographic_Caucasus_Urals_boundary_%28with_borders%29.svg/537px-Europe_orthographic_Caucasus_Urals_boundary_%28with_borders%29.svg.png",
    "numberOfRecipes": 45,
    "title": "Italian"
  },
  "ingredients": [
    {
      "fullName": "4 egg whites",
      "id": 15429,
      "ingredient_id": 204785,
      "name": "egg whites",
      "recipe_id": 1494
    },
    {
      "fullName": "1 Large Eggplant, peeled and sliced into 1/4\" rounds",
      "id": 15430,
      "ingredient_id": 21572,
      "name": "eggplant",
      "recipe_id": 1494
    },
    {
      "fullName": "Fat Free Parmesan Cheese",
      "id": 15431,
      "ingredient_id": null,
      "name": "fat free parmesan cheese",
      "recipe_id": 1494
    },
    {
      "fullName": "2 C favorite tomato sauce (please make your own, it's so easy and so much yummier)",
      "id": 15432,
      "ingredient_id": 185246,
      "name": "tomato sauce",
      "recipe_id": 1494
    }
  ],
  "recipe": {
    "calories": 151,
    "cuisine_id": 59,
    "id": 1494,
    "imageURL": "https://spoonacular.com/recipeImages/17-Day-Diet-Eggplant-Parmesan-563407.jpg",
    "numberOfSteps": 6,
    "readyInMinutes": 120,
    "servings": 2,
    "steps": "Pre-heat oven to 400°F Mix Fat Free (shaker) Parmesan Cheese with a couple dashes, paprika and fresh ground parmesan cheese.Peel the eggplant and slice into 1/4\" thick rounds Whisk the egg whites until frothy Dip the eggplant slices into the egg whites until coated - lightly dip each side into the parmesan cheese mixture and lay on a vented broiler sheet Put in 400°F oven for 20 minutes, flip and bake another 10 minutes Serve topped with your homemade tomato sauce",
    "title": "17 Day Diet Eggplant Parmesan"
  }
```

### To find out what recipes an ingredient is in:

GET http://boilerpl8.me/api/ingredients/ingredient_id/recipes/

Sample Response:  
200  
HEADERS  
Content-Type:application/json    
BODY  
```
{
  "ingredient": {
    "brand": "Eggplant",
    "category": "Fruits / Nuts / Vegetables",
    "id": 21572,
    "imageURL": "http://cdn.foodfacts.com/images/products/21572.jpg",
    "serving_size": "1 Avg Eggplant",
    "title": "Eggplant",
    "total_weight": "1 Avg"
  },
  "recipes": [
    {
      "id": 198,
      "name": "West African Peanut Stew"
    },
    {
      "id": 1451,
      "name": "Eggplant Turkey Lasagna"
    },
    {
      "id": 1455,
      "name": "Eggplant Parmesan"
    },
    {
      "id": 1494,
      "name": "17 Day Diet Eggplant Parmesan"
    }
  ]
}
```




