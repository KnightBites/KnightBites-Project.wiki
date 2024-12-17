## 1. Overview
The Food Review and Creation System is a relational database model that manages users, dishes, food reviews, custom food creations, and associated ingredients. It also includes additional static content like prayers.

The model supports:

* User-generated food reviews for dishes.
* Food creations with ingredients linked to users.
* Dishes with attributes such as meal times and dietary information.

## 2. Entities and Attributes
### 2.1 User

The User entity represents individuals who interact with the system, submit reviews, or create custom dishes.

Attribute | Type | Description
-- | -- | --
id | Integer (PK) | Unique identifier for each user.
email | String | User's email address.
username | String | Display name of the user.
password | String | User's hashed password.
vegan | Boolean | Indicates if the user is vegan.
vegetarian | Boolean | Indicates if the user is vegetarian.
halal | Boolean | Indicates if the user follows halal.

### 2.2 Review
The Review entity represents user feedback submitted for dishes.

Attribute | Type | Description
-- | -- | --
rating | Integer | Rating provided by the user.
comment | String | User's comment on feedback.
date | DateTime | Date the review was submitted.

* Foreign Keys: 
     * user_id -> References User
     * dish_id -> References Dish

### 2.3 Dish
The Dish entity represents available meals or food items.

Attribute | Type | Description
-- | -- | --
name | String | Name of the dish.
dining hall | String | Dining hall where the dish is served.
breakfast | Boolean | Indicates if the dish is for breakfast.
lunch | Boolean | Indicates if the dish is for lunch.
dinner | Boolean | Indicates if the dish is for dinner.
vegan | Boolean | Indicates if the dish is vegan.
vegetarian | Boolean | Indicates if the dish is vegetarian.
halal | Boolean | Indicates if the dish is halal
image | String | Path or URL to an image of the dish.
description | Text | Detailed description of the dish.

### 2.4 Uppercrust Creation
The Uppercrust Creation entity represents user-submitted custom food creations, possibly involving specific ingredients.

Attribute | Type | Description
-- | -- | --
creator | Integer (FK) | References the User entity.
creation name | String | Name of the custom food creation.
comment | String | Notes or comments about the creation.
date | DateTime	| Date the creation was submitted.
creation ingredients | String | List or description of ingredients.

### 2.5 Uppercrust Ingredient
The Uppercrust Ingredient entity represents ingredients that can be used in custom food creations.

Attribute | Type | Description
-- | -- | --
name | String (PK) | Name of the ingredient.
category | String | Type or category of the ingredient.

###  2.6 Prayer
The Prayer entity represents static content like prayers that may be referenced or displayed in the system.

Attribute | Type | Description
-- | -- | --
title | String | Title of the prayer.
prayer text | Text | Content or text of the prayer.

## 3. Relationships
### 3.1 User to Review
* Relationship: One-to-Many
* Description: A user can write multiple reviews. Each review is tied to exactly one user.
* Foreign Key: user_id in Review references id in User.

### 3.2 Review to Dish
* Relationship: Many-to-One
* Description: Each review is associated with a single dish. A dish can have multiple reviews.
* Foreign Key: dish_id in Review references name in Dish.

### 3.3 User to Uppercrust Creation
* Relationship: One-to-Many
* Description: A user can create multiple Uppercrust Creations. Each creation has one creator.
* Foreign Key: creator in Uppercrust Creation references id in User.

### 3.4 Uppercrust Creation to Uppercrust Ingredient
* Relationship: Many-to-Many
* Description: An Uppercrust Creation can have multiple ingredients, and an ingredient can be used in multiple creations.

### 3.5 Prayer
* Isolated Table: No relationships are explicitly defined for the Prayer table.

## 4. Usage Notes
1. User Management:
     * The User table stores account and dietary preference information.
     * Passwords should always be securely hashed.

2. Review Submission:
     * A user submits a review for a dish by providing a rating, comment, and submission date.
     * Data integrity is ensured through foreign key relationships.

3. Custom Food Creations:
     * Users can submit custom creations using the Uppercrust Creation entity.
     * Ingredients are managed separately in Uppercrust Ingredient.

4. Dish Management:
     * The Dish table stores meal-related information like meal times, dietary suitability, and descriptions.
     * The vegan, vegetarian, and halal attributes can be used for filtering dishes.

5. Prayer Table:
     * This table is static and can store predefined text, such as prayers or blessings.

## 5. Schema Diagram
Refer to the attached Entity-Relationship Diagram (ERD) for a visual representation of the entities and relationships in the database.

## Image
![image](https://github.com/user-attachments/assets/5a3fefb1-be83-4f5f-95f3-605535e82d39)
