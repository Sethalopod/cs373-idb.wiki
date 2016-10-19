# API

Our API is designed to be quick to setup and easy to use and give you access to all the resources on our website. This makes it easy to programmatically find recipes, cuisines, and ingredients. Our API was documented using Apiary and will be implemented in the future.

## Examples
To query all cuisines offered by boilerpl8 use:

GET http://api.boilerpl8.me/cuisines

Sample response:  
200  
HEADERS  
Content-Type:application/json  
BODY  
```
[
    {
        "numCuisines": 4,
        "cuisines": [
            {
                "id": "1",
                "title": "American"
            }, {
                "id": "2",
                "title": "Mexican"
            }, {
                "id": "3",
                "title": "Chinese"
            }, {
                "id": "4",
                "title": "Indian"
            }
        ]
    }
]
```

To get specific information about a single cuisine use:

GET http://api.boilerpl8.me/cuisine/cuisine_id

Sample response:  
200  
HEADERS  
Content-Type:application/json  
BODY  
```
[
    {
        "title": "American",
        "numberOfRecipes": 1,
        "averageNumberOfIngredientsPerRecipe": 3,
        "continent": "North America",
        "averageCalories": 300
    }
]
```


To get all the information about a specific recipe use:

GET http://api.boilerpl8.me/recipes/recipe_id  


Response
200   
HEADERS   
Content-Type:application/json  
BODY  
```
[
    {
        "title": "GrilledCheese",
        "readyInMinutes": 10,
        "servings": 2,
        "calories": 300,
        "steps": "Heat pan on medium heat. Put cheese between two slices of bread. Cook both sides of the sandwich."
    }
]        
```

To get information about a specific ingredient:  

GET http://api.boilerpl8.me/ingredient/ingredient_id

Response
200
HEADERS
Content-Type:application/json
BODY
```
[
    {
        "title": "Bread",
        "serving_size": "2 slices",
        "total_weight": "1 lb",
        "brand": "Nature's Own",
        "category": "bread"
    }
] 
```