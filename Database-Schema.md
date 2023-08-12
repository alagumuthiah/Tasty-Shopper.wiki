## Users 

| Column Name    | DataType      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| firstName      | VAR CHAR      |                  |
| lastName       | VAR CHAR      | NOT NULL, UNIQUE |
| userName       | VAR CHAR      | NOT NULL, UNIQUE |
| email          | VAR CHAR      | NOT NULL         |
| hashedPassword | VAR CHAR      | NOT NULL         |

- `User` hasMany relationship with `Recipes`
- `User` hasOne relationship with `ShoppingLists`

## Recipes

| Column Name | DataType  | Constraints  |
|-------------|-----------|--------------|
| id          | INTEGER   | PK, NOT NULL |
| userId      | INTEGER   | NOT NULL, FK |
| title       | VAR CHAR  | NOT NULL     |
| cuisine     | ENUM      |              |
| servings    | INTEGER   | NOT NULL     |
| isPublic    | BOOLEAN   | NOT NULL     |
| instruction | VAR CHAR[]|              |
| isPublic    | BOOLEAN   | NOT NULL     |


- `userId` references `Users` table
- `isPublic` has a default value of `true`
- `Recipe` belongsTo relationship with `User`
- `Recipe` belongsToMany relationship with `Ingredients`

## Ingredients

| Column Name | DataType | Constraints  |
|-------------|----------|--------------|
| id          | INTEGER  | PK, NOT NULL |
| name        | VAR CHAR | NOT NULL     |

- `Ingredients` belongsToMany relationship with `Recipe`


## RecipeIngredients

| Column Name  | DataType | Constraints  |
|--------------|----------|--------------|
| id           | INTEGER  | PK, NOT NULL |
| RecipeId     | INTEGER  | NOT NULL, FK |
| IngredientId | INTEGER  | NOT NULL, FK |
| unit         | ENUM     | NOT NULL, FK |
| quantity     | DOUBLE   | NOT NULL, FK |

- `RecipeId` references `Recipes` table
- `IngredientId` references `Ingredients` table
- `RecipeIngredient` is a through relation between `Recipes` and `Ingredients`

## ShoppingLists

| Column Name  | DataType  | Constraints  |
|--------------|-----------|--------------|
| id           | INTEGER   | PK, NOT NULL |
| userId       | INTEGER   | NOT NULL, FK |
| recipeList   | INTEGER []| NOT NULL, FK |

- `userId` references `Users` table
- `ShoppingList` belongs to `User`
