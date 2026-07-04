# ⏰ Employee Shift Login System

A simple Python-based attendance tracking application that checks whether an employee logs in on time or late based on their assigned shift timing and a configurable grace period.

This project was built to practice Python's `datetime` module and understand how real-world attendance systems work in organizations.

---

## 🚀 Features

- Supports multiple shifts:
  - 🌅 Morning Shift
  - 🌇 Evening Shift
  - 🌙 Night Shift

- Accepts employee login time in `HH:MM` format.
- Provides a **5-minute grace period** for each shift.
- Identifies whether the employee is:
  - ✅ On Time
  - ❌ Late
- Calculates and displays the exact delay duration.
- Uses Python's `datetime` module for time calculations.

---

## 🛠️ Built With

- Python 3.x
- datetime module

---

## 📚 Concepts Covered

This project helped in practicing:

- `datetime.strptime()`
- `datetime.strftime()`
- `timedelta()`
- Time comparison
- Functions
- Exception Handling
- Match Case Statements
- User Input Handling

---

## ⏱ Shift Timings

| Shift | Start Time | Grace Time |
|-------|------------|------------|
| Morning | 10:00 AM | 10:05 AM |
| Evening | 04:00 PM | 04:05 PM |
| Night | 10:00 PM | 10:05 PM |

---

## ⚙️ How It Works

1. The user selects a shift.
2. The user enters their login time.
3. The system compares the login time with the shift start time.
4. A 5-minute grace period is applied.
5. The system displays whether the employee is on time or late.
6. If late, the exact late duration is calculated and displayed.

---

## 📸 Sample Execution

### Example 1: On Time

```text
Enter your shift number
1. MORNING
2. EVENING
3. NIGHT

Choice: 1

Enter the login time (HH:MM): 10:04

On Time ✅
```

### Example 2: Late Login

```text
Enter your shift number
1. MORNING
2. EVENING
3. NIGHT

Choice: 1

Enter the login time (HH:MM): 11:00

You are late by: 0:55:00 ❌
```

### Example 3: Evening Shift

```text
Enter your shift number
1. MORNING
2. EVENING
3. NIGHT

Choice: 2

Enter the login time (HH:MM): 17:10

You are late by: 1:05:00 ❌
```

---

## 📂 Project Structure

```text
employee-shift-login-system/
│
├── shift_login.py
├── README.md
└── screenshots/
```

---

## ▶️ Getting Started

### Clone the repository

```bash
git clone https://github.com/<your-username>/employee-shift-login-system.git
```

### Navigate to the project directory

```bash
cd employee-shift-login-system
```

### Run the program

```bash
python shift_login.py
```

---

## 🔮 Future Enhancements

- Employee ID and Name support
- Store attendance records in CSV files
- Database integration using MySQL
- Monthly attendance reports
- Overtime calculation
- Half-day and leave management
- GUI version using Tkinter
- Web version using Flask or Django

---

## 🧠 Learning Outcome

This project helped me understand:

- Real-world usage of the `datetime` module.
- Working with time calculations using `timedelta`.
- Parsing and formatting time using `strptime()` and `strftime()`.
- Designing simple business logic using Python.

---

## 👨‍💻 Author

**Yasin Mohmmad**

Aspiring Python Developer | ECE Graduate | Passionate about solving real-world problems using code.

---

## 🙏 Acknowledgements

Special thanks to **10000 Coders** and **Manivardhan Jakka** for encouraging practical learning and hands-on problem solving.

---

⭐ If you found this project useful, feel free to star the repository and share your feedback.
