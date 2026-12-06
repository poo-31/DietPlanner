# 🥗 DietPlanner – AI/ML-Based Personalized Diet Recommendation System

## 📌 Project Overview

DietPlanner is a Machine Learning-based personalized diet recommendation web application developed using Python and Streamlit. It helps users identify suitable food items based on their health details, dietary preferences, and nutritional requirements.

The application collects user information such as age, gender, weight, height, disease type, food preference, and allergies. Based on the provided information, it calculates the user's Body Mass Index (BMI), predicts their fitness goal, and recommends suitable food items.

The main objective of this project is to make personalized diet planning easier through Machine Learning and data-driven food recommendations.

## ✨ Features

- **User Health Details:** Input age, gender, weight, height, and other health-related information.
- **BMI Calculation:** Automatically calculates Body Mass Index using the user's height and weight.
- **Goal Prediction:** Predicts the user's fitness goal, such as Gain, Maintain, or other supported goals.
- **Personalized Food Recommendations:** Suggests food items based on the predicted goal and user details.
- **Dietary Preferences:** Supports Vegetarian, Non-Vegetarian, and Both food preferences.
- **Disease-Based Filtering:** Allows users to select their disease type for more relevant food recommendations.
- **Allergy Filtering:** Filters out food items containing specified allergens.
- **Nutritional Information:** Displays calories, protein, fat, and carbohydrates for recommended food items.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application development |
| Pandas | Data manipulation and processing |
| NumPy | Numerical computations |
| Scikit-learn | Machine Learning |
| Joblib | Saving and loading trained ML models |
| CSV | Dataset storage |

## 🧠 Machine Learning Implementation

The project uses a trained Machine Learning model to predict the user's dietary goal based on their health-related information.

The prediction is then used to filter and recommend suitable food items from the food dataset.

The recommendation process considers:
- User's predicted fitness goal
- Food type preference
- Disease type
- Allergy information
- Nutritional values

## 📊 Application Workflow

1. User enters personal and health-related details.
2. The application calculates BMI.
3. The trained Machine Learning model predicts the user's goal.
4. Food items are filtered according to dietary preferences.
5. Allergy and disease-based filters are applied.
6. Suitable food items are displayed with nutritional information.

## 📁 Project Structure

```text
DietPlanner/
│
├── app.py
├── diet_model.py
├── diet_model.pkl
├── food_dataset.csv
├── user_health_dataset.csv
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd DietPlanner
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

Alternatively, install the main dependencies:

```bash
pip install streamlit pandas numpy scikit-learn joblib
```

### 4. Run the Application

```bash
streamlit run app.py
```

The application will open in your default browser.

## 📈 Expected Output

The application displays:

- User's calculated BMI.
- Predicted fitness goal.
- Recommended food items.
- Calories and nutritional values.
- Food category and allergen information.

## 🎯 Project Objective

The objective of DietPlanner is to demonstrate how Machine Learning can be integrated with web application development to create personalized food recommendation systems. It combines health information, nutritional datasets, and automated predictions to provide users with relevant dietary suggestions.

## 👩‍💻 Author

**Purva Bendke**

BCA (Honours) – Computer Applications

## 📌 Future Enhancements

- Personalized daily meal plans.
- Calorie intake tracking.
- Weekly diet recommendations.
- Improved recommendation algorithms.
- Interactive nutritional dashboards.
- User profile and recommendation history.

---

**DietPlanner – Smart Nutrition, Personalized Recommendations.**
