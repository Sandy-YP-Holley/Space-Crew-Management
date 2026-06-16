# 🚀 Space Crew Management System

A robust JavaScript-based system designed to manage, filter, sort, and organize astronaut crew data for deep space missions. This project demonstrates intermediate array manipulation techniques, custom sorting algorithms, data structures, and multi-dimensional array iteration.

---

## 🛠️ Features

* **Duplicate ID Validation**: Prevents adding crew members with conflicting unique IDs.
* **Safe Position Swapping**: Swaps crew alignment dynamically using non-mutating `slice()` combined with optimized inline `splice()`.
* **Descending Priority Sorting**: Implements a native **Bubble Sort** algorithm to sort eligible mission candidates based on operational priority.
* **EVA Eligibility Filtering**: Filters down the roster exclusively to crew members authorized for Extravehicular Activity (EVA).
* **Data Chunking**: Splits large team structures into localized, two-dimensional subarrays (chunks) for streamlined group assignments.

---

## 💻 Tech Stack & Concepts

* **Language**: JavaScript (ES6+)
* **Data Structures**: Object Literals, Multidimensional Arrays (2D Arrays)
* **Algorithms**: Bubble Sort, Array Chunking, Deep-copy Array Cloning
* **Methods Used**: `.slice()`, `.splice()`, `.push()`, `for...of` loops, Nested Loop Iteration

---

## 📋 Core Implementation Architecture

### 1. Dynamic Crew Swapping
The system utilizes a secure, inline swapping technique to manipulate indices without data loss:
```javascript
updatedCrew[fromIndex] = updatedCrew.splice(toIndex, 1, updatedCrew[fromIndex])[0];
2. Multi-Dimensional Chunking Loop
Breaks down the eligible roster into teams using an adaptive step increment (i += size):

JavaScript
for (let i = 0; i < crew.length; i += size) {
  chunks.push(crew.slice(i, i + size));
}
🚀 How to Run Locally
Clone or initialize this project directory.

Ensure you have Node.js installed.

Execute the core script using the terminal:

Bash
node index.js
🎯 Project Summary Outcome
When initialized, the application builds a 10-person astronaut roster, safely swaps the 2nd and 5th members, filters out non-EVA ready members, aligns them securely from highest to lowest mission priority, and chunks them into structured team units ready for lunar or orbital dispatch.
EOF
