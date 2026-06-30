# HelpFitnessBody - Nutrition & Exercise Tracker

A comprehensive web application to calculate calories and nutrients from food intake and track daily exercises for better health management.

## Features

### 1. **Food Calorie Calculator**
- Search and select foods from a nutritional database
- Calculate calories per gram of food
- View detailed nutritional information:
  - Protein
  - Carbohydrates
  - Fat
  - Fiber
  - Vitamins & Minerals
- Log daily food intake with portions

### 2. **Exercise Tracker**
- Log various types of exercises (cardio, strength, flexibility, etc.)
- Track duration and intensity
- Calculate calories burned based on:
  - Exercise type
  - Duration
  - User's body weight
  - Intensity level

### 3. **Daily Summary & Analysis**
- Total daily calorie intake from food
- Total daily calories burned from exercises
- Net calorie balance
- Nutritional breakdown (protein, carbs, fats)
- Daily progress visualization with charts

### 4. **User Profile**
- Personal information (age, weight, height, gender)
- Daily calorie goals
- Dietary preferences and restrictions
- Progress tracking over time

## Tech Stack

### Frontend
- HTML5, CSS3, JavaScript
- React.js (optional: for interactive components)
- Chart.js or Chart.js React for data visualization
- Bootstrap 5 for responsive design

### Backend
- Node.js + Express.js (or Python Flask/FastAPI)
- RESTful API design
- JWT authentication

### Database
- MongoDB or PostgreSQL
- Collections/Tables:
  - Users
  - FoodLog
  - ExerciseLog
  - UserProfiles

### Data Sources
- Nutritional Data: USDA FoodData Central API / Spoonacular API
- Exercise Data: Built-in database or Fitness API

## Project Structure

```
helpfitnessbody/
├── frontend/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── app.js
│   │   ├── food-calculator.js
│   │   └── exercise-tracker.js
│   └── assets/
├── backend/
│   ├── server.js
│   ├── config/
│   │   └── database.js
│   ├── routes/
│   │   ├── foods.js
│   │   ├── exercises.js
│   │   └── users.js
│   ├── models/
│   │   ├── User.js
│   │   ├── FoodLog.js
│   │   └── ExerciseLog.js
│   └── middleware/
│       └── auth.js
├── database/
│   ├── nutritional_data.json
│   └── exercise_data.json
├── .gitignore
├── package.json
└── README.md
```

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- MongoDB or PostgreSQL

### Installation

1. Clone the repository
```bash
git clone https://github.com/gfreelance578-pixel/helpfitnessbody.git
cd helpfitnessbody
```

2. Install dependencies
```bash
npm install
```

3. Create a `.env` file with:
```
DB_URI=your_database_uri
API_KEY=your_nutrition_api_key
PORT=5000
```

4. Start the server
```bash
npm start
```

## API Endpoints

### Food Management
- `GET /api/foods/search?q=rice` - Search food
- `GET /api/foods/:id` - Get food details
- `POST /api/foodlog` - Log food intake
- `GET /api/foodlog/:userId` - Get user's food log

### Exercise Management
- `GET /api/exercises` - Get exercise types
- `POST /api/exerciselog` - Log exercise
- `GET /api/exerciselog/:userId` - Get user's exercise log

### User Management
- `POST /api/users/register` - Register user
- `POST /api/users/login` - Login
- `GET /api/users/:id` - Get user profile
- `PUT /api/users/:id` - Update user profile

## Usage Example

### Calculate Calories in Food
```javascript
// Request
GET /api/foods/search?q=rice&quantity=100

// Response
{
  "name": "Rice (cooked)",
  "quantity": 100,
  "unit": "grams",
  "calories": 206,
  "nutrients": {
    "protein": 4.3,
    "carbohydrates": 45.0,
    "fat": 0.3,
    "fiber": 0.4
  }
}
```

### Log Exercise
```javascript
// Request
POST /api/exerciselog
{
  "userId": "user123",
  "exerciseType": "running",
  "duration": 30,
  "intensity": "moderate",
  "weight": 75
}

// Response
{
  "exerciseId": "ex123",
  "caloriesBurned": 285,
  "message": "Exercise logged successfully"
}
```

## Contribution

Feel free to contribute! Please follow these steps:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add YourFeature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

## License

This project is open source and available under the MIT License.

## Support & Contact

For questions or suggestions, please open an issue on the GitHub repository.

---

**Let's help people achieve their fitness goals! 💪**
