# Smart-Meal-Planner
A Python desktop project that calculates personalized calorie needs and generates nutrition-balanced meal plans using Tkinter GUI. 

# 🍽️ Smart Meal Planner

A desktop application built with Python & Tkinter that generates personalized meal plans based on a user's body metrics, activity level, and calorie needs.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-orange)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 About The Project

**Smart Meal Planner** calculates a user's **Basal Metabolic Rate (BMR)** and **Total Daily Energy Expenditure (TDEE)** using the **Harris-Benedict Equation**, then generates a randomized, nutrition-balanced meal plan across four food categories: **Protein, Carbohydrates, Fats, and Vitamins & Minerals.**

The app takes in:
- Weight (kg)https://github.com/BuildWithAnimesh
- Height (cm)
- Age
- Gender
- Activity Level (5 tiers, from sedentary to extra active)
- Number of meal courses desired

...and outputs a complete meal plan with calorie breakdowns per food item.

---

## ✨ Features

- 🧮 **BMR & TDEE Calculation** using the scientifically recognized Harris-Benedict formula
- 🥗 **Nutrition-Balanced Meal Generation** pulling from a categorized food knowledge base (28+ food items)
- 🎚️ **Activity Level Selector** with 5 customizable activity tiers
- 🖥️ **Simple, Clean GUI** built with Tkinter — no external dependencies required
- 🔢 **Adjustable Course Count** — generate anywhere from 1 to N meal courses
- 📊 **Per-Item Calorie Breakdown** showing exact kcal contribution of each food

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **GUI Framework:** Tkinter (Python's built-in standard library — no extra installs needed)
- **Core Logic:** Custom BMR/TDEE calculation engine + randomized meal generation algorithm

---

## 🚀 Getting Started

### Prerequisites
You just need Python 3 installed. Tkinter ships with most standard Python installations.




## 🎮 Usage

1. Launch the app: `python Meal_Planner.py`
2. Enter your weight, height, age, and gender
3. Select your activity level from the radio buttons
4. Enter how many meal "courses" you'd like generated
5. Click **Calculate**
6. View your personalized meal plan with calorie breakdowns in the results panel

---

## 🧠 How It Works

1. **BMR Calculation** — Uses the Harris-Benedict Equation (gender-specific formulas) to estimate resting metabolic rate.
2. **TDEE Calculation** — Multiplies BMR by an activity factor (1.2 to 1.9) based on the user's selected activity level.
3. **Meal Generation** — Randomly selects one food item from each of the 4 nutrient categories per course, assigns a random serving size (1–4), and calculates the resulting calorie count.

---

## 🗺️ Roadmap / Future Improvements

- [ ] Replace random food selection with a **goal-based algorithm** that hits target daily calories precisely
- [ ] Add **dietary preference filters** (vegetarian, vegan, keto, allergies)
- [ ] Persist meal plans to a file (CSV/JSON export)
- [ ] Add data visualizations (calorie breakdown pie chart) using `matplotlib`
- [ ] Migrate GUI to a more modern framework (e.g., `customtkinter` or a web-based version with Flask/Streamlit)
- [ ] Add unit tests for BMR/TDEE calculations

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](../../issues).

---

## 👤 Author

**Animesh Deshmukh**
- GitHub: [BuildWithAnimesh]((https://github.com/BuildWithAnimesh))
- LinkedIn: [Animesh Deshmukh](linkedin.com/in/animesh-deshmukh )

---

⭐️ If you found this project interesting, consider giving it a star!

