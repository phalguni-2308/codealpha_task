# codealpha_task1 
# 📚 GPA & CGPA Calculator (C++)

> A simple, console-based C++ program to calculate a student's Semester GPA and overall Cumulative GPA (CGPA) based on course grades and credit hours.

---

## 📌 Overview

This project is a beginner-friendly C++ application designed to help students compute their academic performance. It takes input for multiple courses, calculates total grade points, computes the semester GPA, and optionally factors in previous academic records to determine the overall CGPA.

---

## ✨ Features

- **Dynamic Course Entry** – Input any number of courses for the current semester.
- **Grade & Credit Input** – Enter grade points (e.g., 4.0 for A, 3.0 for B) and credit hours for each course.
- **Automatic Calculations** – Computes total credits, total grade points, and Semester GPA.
- **Individual Display** – Shows a breakdown of grades and credits for each course.
- **Overall CGPA Support** – Optionally add previous semester's CGPA and total credits to calculate your cumulative CGPA.
- **Input Validation** – Handles invalid credit hours (defaults to 1) and prevents division by zero.

---

## 🛠️ Requirements

- A **C++ compiler** (e.g., `g++`, Clang, or MSVC).
- (Optional) **VS Code** with the C/C++ extension for editing and running.

---

## 🚀 How to Compile & Run

### Method 1: Using Terminal / Command Prompt

1. **Save the code** as `gpa_calculator.cpp`.
2. Open your terminal and navigate to the folder containing the file.
3. Compile the code using `g++`:
   ```bash
   g++ gpa_calculator.cpp -o gpa_calculator
