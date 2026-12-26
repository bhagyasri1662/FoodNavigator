# 🍽️ FoodNavigator

FoodNavigator is a food discovery web application built with Python and Flask. It helps users discover food centers and search for places based on food names, areas, and food categories.

## ✨ Features

- Browse available food centers.
- Search food centers by name, area, or food type.
- Search using common food names such as idly, dosa, chicken, and biryani.
- Map individual food keywords to broader food categories.
- Store food center information using an SQLite database.
- Display shop and menu images.

## 🛠️ Technologies Used

- **Python** – Backend programming
- **Flask** – Web framework
- **SQLite** – Database management
- **HTML** – Webpage structure
- **CSS / Bootstrap** – Frontend styling

## 📁 Project Structure

```text
FoodNavigator/
│
├── app.py
├── init_db.py
├── database.db
├── README.md
├── .gitignore
│
├── static/
│   ├── images/
│   └── survey_data.csv
│
└── templates/
    ├── index.html
    ├── food_list.html
    ├── food_details.html
    ├── add_food.html
    ├── admin_dashboard.html
    └── login.html
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/bhagyasri1662/FoodNavigator.git
cd FoodNavigator
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
```

### 3. Activate the virtual environment

Windows:

```bash
venv\Scripts\activate
```

### 4. Install Flask

```bash
pip install flask
```

### 5. Initialize the database (if needed)

```bash
python init_db.py
```

### 6. Run the application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000/
```

## 📌 Database

The application uses SQLite to store food center information, including names, locations, food categories, prices, opening hours, and image references.

## 👩‍💻 Project

FoodNavigator – Food Discovery Web Application.