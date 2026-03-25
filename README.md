# Nutrio

Nutrio is a smart meal recommendation system that helps users decide what to cook based on their pantry, dietary preferences, and personal goals.

The system combines user profile data, pantry ingredients, and search inputs like time and calorie goals to generate personalized recipe recommendations.

---

## Features

- Personalized user profile (diet, intolerances, preferred cuisines)
- Pantry tracking system
- Smart recipe recommendations using Spoonacular API
- Hybrid ranking algorithm (TF-IDF + heuristic scoring)
- Time and calorie aware suggestions
- Cooking history tracking
- Automatic pantry updates after cooking

---

## How It Works

1. The user sets up their profile and pantry  
2. The user enters a time limit and calorie goal  
3. The system retrieves recipes from the Spoonacular API  
4. Recipes are ranked based on:
   - Pantry ingredient coverage  
   - Ingredient similarity (TF-IDF)  
   - Time and calorie fit  
   - Cuisine preference  
   - User history and favorites  
5. The top 10 recipes are returned to the user  
6. When a recipe is selected, the pantry and history are updated  

---

# Nutrio

Nutrio is a smart meal recommendation system that helps users decide what to cook based on their pantry, dietary preferences, and personal goals.

The system combines user profile data, pantry ingredients, and search inputs like time and calorie goals to generate personalized recipe recommendations.

---

## Features

- Personalized user profile (diet, intolerances, preferred cuisines)
- Pantry tracking system
- Smart recipe recommendations using Spoonacular API
- Hybrid ranking algorithm (TF-IDF + heuristic scoring)
- Time and calorie aware suggestions
- Cooking history tracking
- Automatic pantry updates after cooking

---

## How It Works

1. The user sets up their profile and pantry  
2. The user enters a time limit and calorie goal  
3. The system retrieves recipes from the Spoonacular API  
4. Recipes are ranked based on:
   - Pantry ingredient coverage  
   - Ingredient similarity (TF-IDF)  
   - Time and calorie fit  
   - Cuisine preference  
   - User history and favorites  
5. The top 10 recipes are returned to the user  
6. When a recipe is selected, the pantry and history are updated  

---

## Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/nutrio.git
cd nutrio/backend
```

### 2. Create virtual environment
```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies
```bash
pip install requirements.txt
```

### 4. Add API key in an .env file within backend/
API_KEY=your_spoonacular_api_key

### 5. Start Backend Server
```bash
python app.py
```

### 6. Start Frontend
```bash
cd Frontend - Flutter
flutter pub get
flutter run
```