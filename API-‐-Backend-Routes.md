The following are the endpoints exposed as part of the Tasty Shopper application for interacting with the database.

## Users

* `SignUp` - POST  `/users/signup`
* `Login` - POST `/users/login`
* `Logout` - DELETE `/users/logout`

## Recipes

* View Recipes - GET `/recipes/?queryParams`
* Add Recipe - POST `/recipes`
* View My own Recipes - GET `/recipes/myRecipes`
* View public Recipes - GET `/recipes/publicRecipes`
* View specific Recipe - GET `/recipes/:recipeId`
* Update a specific Recipe - PUT `/recipes/:recipeId`
* Delete a specific Recipe - DELETE `/recipes/:recipeId`

## Ingredients

* View Ingredient - GET `/ingredients/?queryParams`
* View all Ingredient - GET `/ingredients`
* Add Ingredient - POST `/ingredients`
* Update Specific Ingredient - PUT `/ingredient/:ingredientId`

## ShoppingList

* View Shopping List - GET `/shoppingList/:userId`
* Add Items(Recipes to Shopping List - PUT `/shoppingList`
* Remove Item from Shopping List - DELETE `/shoppingList/:recipeId`
* Clear the Shopping List - DELETE `/shoppingList`
