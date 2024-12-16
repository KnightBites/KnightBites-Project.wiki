# Overview
This ERD describes the relationships between users, food services workers, cafeterias, dishes, ratings, and comments within the system. It models the structure of the app's database.
## Entities and Relationships
### 1. User
* Description: Represents the general user of the system, who can interact as either a Customer or Food Services Worker.
* Attributes:
     * UserID (Primary Key)
     * Name
     * Email
* Relationships:
     * A User can act as a Customer (1:1 relationship).
     * A User can also act as a Food Services Worker (0..* relationship).
### 2. Customer
* Description: Represents users who interact with dishes by leaving ratings and comments.
* Attributes:
     * CustomerID (Primary Key, linked to UserID)
* Relationships:
     * A Customer can leave Ratings (0..*).
     * A Customer can leave Comments (0..*).
### 3. Food Services Worker
* Description: Represents workers in the system responsible for managing cafeteria dishes.
* Attributes:
     * WorkerID (Primary Key, linked to UserID)
* Relationships:
     * A Food Services Worker can manage Dishes (0..*).
### 4. Dish
* Description: Represents individual food items served in cafeterias.
* Attributes:
     * DishID (Primary Key)
     * Name
     * Description
* Relationships:
     * Each Dish can belong to one Cafeteria (1:1).
     * Each Dish can receive Ratings (0..*).
     * Each Dish can receive Comments (0..*).
### 5. Cafeteria
* Description: Represents cafeterias where food is served.
* Attributes:
     * CafeteriaID (Primary Key)
     * Location
* Relationships:
     * A Cafeteria can have multiple Dishes (0..*).
     * A Cafeteria can be linked to Food Services Workers (0..*).
### 6. Rating
* Description: Represents user-provided ratings for dishes.
* Attributes:
     * RatingID (Primary Key)
     * Value (e.g., stars from 1-5)
* Relationships:
     * A Rating is given by a Customer (0..*).
     * A Rating is linked to one Dish (1:1).
### 7. Comment
* Description: Represents user-provided comments about dishes.
* Attributes:
     * CommentID (Primary Key)
     * Content (Text)
* Relationships:
     * A Comment is given by a Customer (0..*).
     * A Comment is linked to one Dish (1:1).
## Key Relationships Summary
1. User ↔ Customer: A User can act as a Customer (1:1).
2. User ↔ Food Services Worker: A User can act as a Food Services Worker (0..*).
3. Customer ↔ Rating: A Customer can give multiple Ratings to Dishes (0..*).
4. Customer ↔ Comment: A Customer can write multiple Comments on Dishes (0..*).
5. Dish ↔ Cafeteria: Each Dish belongs to one Cafeteria, and each Cafeteria can serve multiple Dishes.
6. Dish ↔ Rating: Each Dish can receive multiple Ratings.
7. Dish ↔ Comment: Each Dish can have multiple Comments.
8. Food Services Worker ↔ Dish: Workers can manage multiple Dishes.
## Cardinality Summary
* User → Customer: 1:1
* User → Food Services Worker: 0..*
* Customer → Rating: 0..*
* Customer → Comment: 0..*
* Dish → Cafeteria: 1:1
* Cafeteria → Dish: 0..*
* Dish → Rating: 0..*
* Dish → Comment: 0..*
## Images
![image](https://github.com/user-attachments/assets/21f1f828-c17e-49ee-9fd9-72140784179c)
