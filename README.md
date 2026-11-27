# GDG C++ Fundamentals: Student Grade Calculator

**A small C++ console program from a Google Developer Groups (GDG) programming-fundamentals track. It reads a student's name and three scores, validates them, and prints the average and a letter grade.**

![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)

## How it works

1. Reads the student name with `getline`.
2. Reads three grades. If any grade is outside 0 to 100, it prints `INVALID Score` and stops.
3. Computes the average of the three grades.
4. Maps the average to a letter grade: **A** 90+, **B** 80+, **C** 70+, **D** 60+, **F** below 60.
5. Prints the name, the average and the grade.

## Build and run

```bash
git clone https://github.com/ahmedbadawix77x-gif/GDG-Cpp-Fundamentals.git
cd GDG-Cpp-Fundamentals/cpp-project
g++ -std=c++17 -Wall -o grades main.cpp
./grades
```

Example:

```
Enter student name: Sara Ali
Enter three grades: 92 85 88
Student Name: Sara Ali
Final Average: 88.3333
Grade: B
```

## Contents

- `cpp-project/main.cpp`: the program.
- `Programming fundamentals 1.pdf`: course material.

## Concepts practised

Input and output streams, conditionals, input validation, arithmetic with `double`, and `char` grade mapping.

## Author

**Ahmed Badawy**, Data Engineer and web developer.
GitHub: [@ahmedbadawix77x-gif](https://github.com/ahmedbadawix77x-gif) · Portfolio: [ahmed-badawy-portfolio.vercel.app](https://ahmed-badawy-portfolio.vercel.app)
