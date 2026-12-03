# iChop — Discover, Collect & Cook

iChop is a React Native Expo mobile recipe app that brings cooking inspiration to your fingertips. Discover delicious recipes, explore new dishes, and share your own creations while making cooking simple, fun, and enjoyable.

## Android APK

[Download iChop from EXPO.DEV](https://expo.dev/artifacts/eas/sKye_GJSe0GH0A3ltcLBhI3OTdqc8-7Op0U_PWwIS3k.apk)  
or [Download iChop GitHub release](https://github.com/PavNedNed/ReactNative-Project---iChop-App/releases/download/v1.0.4/application-67a85693-df34-41e1-a54c-9880f03fb1e1.apk)  

Open the link on your Android device and select Install to download the APK.

## Technologies

- React Native and Expo
- React Navigation — Stack and Bottom Tabs
- Supabase — Authentication, PostgreSQL, and Storage
- AsyncStorage — persistent authentication session
- Expo Camera & ImagePicker

## Installation and Setup

### Requirements

- Node.js and npm
- An Android phone or emulator
- Access to the configured Supabase backend

### 1. Clone the repository

```bash
git clone https://github.com/PavNedNed/ReactNative-Project---iChop-App.git
```

Open the downloaded project folder:

```bash
cd ReactNative-Project---iChop-App
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

I have sent the .env file to the SoftUni mentors team.

```env
EXPO_PUBLIC_SUPABASE_URL=your_supabase_project_url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_supabase_publishable_key
```

### 4. Start the application

```bash
npx expo start
```

For an installed development build:

```bash
npx expo start --dev-client
```

After changing environment variables, restart Metro:

```bash
npx expo start --clear
```

## Functional Guide

### Application Overview

**Name:** iChop  
**Category:** Food & Cooking / Recipe Management  

The application helps users discover and manage recipes, explore new dishes, and share their own creations. Users can browse recipes, view cooking instructions, add their own recipes, and enjoy a simple and engaging cooking experience.

### User Access

| User | Available functionality |
| --- | --- |
| Guest | Registration and Login |
| Signed-in user | Home, MyRecipes, Create/Edit/Delete recipes |

The app's navigation is controlled by the Supabase session, ensuring that only authenticated users can access the main application screens.

### Authentication

Users can create an account by providing their name, email, password, and password confirmation.  
They can sign in using their email and password through Supabase authentication, with their session stored locally to remain logged in after restarting the app.  
When login-in the user is redirected to the Home catalog Screen - the first from the Tabs navigator.  
Logging out ends the current session and redirects users to the authentication screens.

### Navigation

#### Root Navigation Logic
App.js checks isAuthenticated variable from the session and lets the user continue to the RootNavigator, which holds nested screens.
If isAuthenticated is false, the user is forwarded to AuthNavigator.

The application combines Stack Navigators with a Bottom Tab Navigator.

The main tabs are:

- **Home** — preview of the latest recipes (HomeNavigator - stack navigator)
- **My Recipes** — current user recipes (MyRecipesNavigator - stack navigator)
- **Add Recipe** — create recipe screen (AddRecipeScreen - single screen)

Home contains nested Details and Edit screens.  
My Recipes contains the nested Details and Edit screens.  

After an Edit or Delete is called, then uses the goBack() command and refreshes the previous screen.

### List → Details Flow

Selecting a recipe from Home or My Recipes screens, passes its data to the details screen and shows an option to Delete or Edit recipe if the user is the owner, or to Like the recipe if it is not the owner.

The shown details are:
- Title;
- Description;
- Instruction;
- Type (Gluten Free, Dairy Free and Vegan) - Booleans;
- Difficulty of preparation (1-10 - slider);

All data is received by route parameters.

### Backend and Data Operations

Application data comes from Supabase.

| Operation | Usage |
| --- | --- |
| Read | All users can Read/View the recipes and likes |
| Create | Any logged-in user can Create a recipe and like another user's recipe |
| Update | The owner can Edit/Update the reciepe |
| Delete | The owner can Delete the recipe  |

The Create, Edit, Delete, and Read(fetch) operations are handled by a custom hook(useSupabaseTable.js).
Each CRUD operation is performed through calls to the Supabase SDK.

Row Level Security restricts access to user-owned records.

Home and My Recipe screens allow pull-to-refresh functionality.
Home is being updated whenever a recipe is created or updated, via state or pull-to-refresh.
My Recipes is being refreshed every time the screen is focused.

### Forms and Validation

Login validates:

- The email should exist;
- The password should exist;

Registration validates:

- Required display name, email, password, and confirmation;
- A minimum password length of 6 characters;
- The email should be valid;
- Matching password confirmation;

Creating recipe validates:
- title (min 3 chars);
- description (min 10 chars);
- instructions (min 10 chars);

The AddRecipeScreen uses also non-text controls:

- 3 checkboxes - Dairy Free, Gluten Free, and Vegan.
- Slider - 1-10 scale for difficulty of preparation.

Forms use keyboard-aware layouts and configured ScrollView, and safe area.  

The recipe Edit form is similar to the Creating recipe form, it has the same validation.

### Native Device Features

The application uses Expo Camera and Expo ImagePicker.
When a user creates a recipe he can take a photo (after a permission is granted) or choose a photo from gallery, and save it to the Supabase storage.
After the edit button is clicked the image is shown on the recipe entry in the Home catalog, the MyRecipes catalog and in the Details screen.

### Loading and Error Handling

The application displays loading indicators while fetching data and provides error messages when requests are unsuccessful.  
Users can refresh recipe lists and retry failed requests.  
An internet connection is required to load and manage recipes, as the application does not provide full offline functionality or data synchronization.

When users enter an incorrect email or password during login, an appropriate error message is displayed.  
During registration, users are notified if the email address is already in use, and the registration is unsuccessful.  
If recipes cannot be loaded due to network issues, the application displays a clear error message.

### Typical User Flow

1. Register or log in.
2. View the Home catalog.
3. Open recipe and view details.
4. Go to AddRecipeScreen and create a recipe from scratch.
5. Go to MyRecipes screen and view the created recipe.
6. Edit or Delete the recipe.
7. Like or Unlike a recipe from a another user.

---
# Pre-filled data:
The application has registered two users for testing:

### user 1:
email: pavel@abv.bg
password: 123456

### user 2:
email: mitko@abv.bg
password: 123456

The have 5 listings in total with some likes between eachother.