## Overview
The app KnightBites allows users to browse food options, leave ratings and reviews, and manage their accounts through an intuitive user interface. The mockup illustrates the following UI screens and their flows:
1. Home Screen (Food List View)
1. Food Detail Screen
1. Login Screen
1. Register Screen
1. User Profile Screen

## 1. Home Screen (Food List View)
### Description
The Home Screen is the main hub for users to search and browse available food items.
### Components
* Search Bar: Allows users to search for specific food items.
* Category Dropdown: Users can filter food items by categories (e.g., "Commons").
* Food List: A list of food items with the following details:
     * Food Image
     * Food Name
     * Star Rating (Total Rating)
     * "More Info" Link: Takes the user to the Food Detail Screen.
     * "Leave a Review" Link
     * Location: Indicates where the food is available.
     * Rating Stars: Allows users to leave a rating directly.
### Navigation
* Clicking "More Info" navigates to the Food Detail Screen.
* The Profile Icon (top-right) navigates to the User Profile Screen.

## 2. Food Detail Screen
### Description
This screen provides detailed information about a selected food item and allows users to leave comments and ratings.
### Components
* Food Image Placeholder
* Food Name
* Total Rating: Displays overall user ratings.
* Location: Lists where the food item is available.
* User Rating: Interactive star rating input for users to submit their own rating.
* Comment Box: Allows users to leave comments about the food.
* Comments Section: Displays comments left by other users.
### Navigation
* Users can return to the Home Screen using the navigation back option.

## 3. Login Screen
### Description
Allows users to log into their existing accounts.
### Components
* Email Field: Input for the user's email address.
* Password Field: Input for the user's password.
* "Log In" Button: Authenticates user credentials.
* "Register" Link: Navigates to the Register Screen.
### Navigation
* Users click "Register" to proceed to the Register Screen.
* Successful login redirects to the Home Screen.

## 4. Register Screen
## Description
New users can create an account using this screen.
### Components
* Email Field: Input for the user's email address.
* Password Field: Input for the user's desired password.
* Confirm Password Field: Input to confirm the password.
* "Sign In" Button: Creates a new user account and redirects to the Home Screen.

## 5. User Profile Screen
### Description
Displays and allows management of the user's account information.
### 3.Components
* Logo: Top branding area.
* User Profile Icon
* Name: Displays the user's full name.
* Username: Displays the user's chosen username.
* Email: Displays the user's email address.
* Password: Placeholder for password (hidden).
* "Log Out" Button: Logs the user out of the app and redirects to the Login Screen.
### Navigation
* Users can log out to return to the Login Screen.
* Accessed via the Profile Icon on the Home Screen.

## UI Flow Summary
The flow between the screens can be summarized as follows:
1. * Home Screen → Food Detail Screen (via "More Info").
2. * Home Screen → User Profile Screen (via Profile Icon).
3. * Login Screen → Register Screen (via "Register" link).
4. * Register Screen → Home Screen (on successful registration).
5. * Login Screen → Home Screen (on successful login).
6. * User Profile Screen → Login Screen (via "Log Out").

## Image
![image_2024-12-16_175037417](https://github.com/user-attachments/assets/a6c1648b-cb77-4673-94ab-ed773718c3ab)
