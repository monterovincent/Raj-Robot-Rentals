# Raj's Robot Rentals - Mini JavaScript Project

## Overview
Raj's Robot Rentals is a simple interactive webpage that demonstrates the fundamentals of **JavaScript DOM manipulation** and **event handling**. The project allows users to switch between two robot models and set the number of rental days, with the total cost dynamically calculated and displayed on the page.

This project is part of a JavaScript lab focused on integrating scripts into a web page and deploying it online using GitHub Pages.

---

## 🧠 Project Purpose
The goal of this project is to practice:
- Connecting JavaScript with HTML elements using `document.getElementById()`
- Handling user events (button clicks)
- Using variables, functions, and conditional logic to update webpage content dynamically
- Understanding how to structure a small interactive web app

---

## ⚙️ How It Works
1. The webpage displays a robot rental calculator.
2. The user can:
   - **Switch Models:** Toggle between Model XYZ ($100/day) and Model CPRG ($213/day)
   - **Change Duration:** Enter the number of days to rent via a prompt
3. The total cost automatically updates based on model and duration.

Example:
- Default: Model XYZ for 0 days = $0.00
- Change Duration to 5 days → $500.00
- Switch to Model CPRG → $1065.00

---

## 📁 Folder Structure
```
project-folder/
│
├── index.html
├── scripts/
│   └── scripts.js
├── styles/
│   └── styles.css
└── images/
    └── robot.jpg
```

### Key Files:
- **index.html** – The webpage structure and buttons.
- **scripts/scripts.js** – JavaScript logic controlling the app.
- **styles/styles.css** – Basic styling for layout and buttons.

---

## 🧩 JavaScript Logic Summary
```javascript
let modelName = "XYZ";  // stores current model
let duration = 0;        // stores rental days

function recalculate() {
  let costLabel = document.getElementById("calculated-cost");
  let totalCost = 0;

  if (modelName === "XYZ") totalCost = duration * 100;
  else if (modelName === "CPRG") totalCost = duration * 213;

  costLabel.innerHTML = totalCost.toFixed(2);
}
```
- The `recalculate()` function updates the displayed cost based on `modelName` and `duration`.
- `changeModel()` toggles between robot models.
- `changeDuration()` prompts the user for days and updates the total.

---

## 🚀 How to Run the Project
1. Ensure your folder structure matches the one above.
2. Open `index.html` in any web browser.
3. Click the buttons:
   - **Switch Model** → toggles between robot models.
   - **Change Duration** → asks for rental days.
4. Watch the total cost update live.

### Optional: Deploy Online
- Push your files to a GitHub repository.
- Go to **Settings → Pages → Deploy from main branch**.
- Access your live page via the generated GitHub Pages URL.


## 🧰 Technologies Used
- **HTML5** – Structure
- **CSS3** – Styling
- **JavaScript (ES6)** – Logic and interactivity

---

## 🏁 Learning Outcomes
By completing this project, you will:
- Understand how JavaScript connects with HTML elements.
- Learn to use variables and functions for dynamic page behavior.
- Gain confidence deploying a simple website using GitHub Pages.

---

**Created by:** Ebube Okutalukwe  
**Course:** CPRG 216 – Web Development  
**Lab:** Using JavaScript and Deploying a Website

