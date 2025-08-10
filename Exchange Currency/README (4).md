# 💱 Currency Exchange System (C++ OOP)

A console-based application built with **C++ Object-Oriented Programming (OOP)** principles for managing and converting currencies.  
This project demonstrates **encapsulation**, **abstraction**, and **modular design** through separate classes for currency operations, input validation, and screen management.

---

## 📌 Features
- **Find currency** by code or country
- **List all available currencies**
- **Convert between two currencies** using live exchange rates
- **Update currency exchange rates** easily
- **Input validation** to avoid invalid data
- **OOP structure** for better maintainability and scalability

---

## 🛠 OOP Design
The project is split into several classes, each responsible for a specific part of the system:
- **`clsCurrency`** – Represents a currency and its exchange rate.
- **`clsCurrencyCalculatorScreen`** – Handles currency conversion interface.
- **`clsFindCurrencyScreen`** – Handles searching by code or country.
- **`clsInputValidate`** – Validates user input.
- **`clsScreen`** – Base class for screen formatting.
- **`clsUpdateCurrencyRateScreen`** – Allows updating currency rates.
- **`clsCurrenciesListScreen`** – Displays all available currencies.

This modular structure makes the code **reusable** and **easy to extend**.

---

## 📂 Project Structure
```
CurrencyExchange/
│
├── include/                   # Header files (.h)
│   ├── clsCurrency.h
│   ├── clsCurrencyCalculatorScreen.h
│   ├── clsFindCurrencyScreen.h
│   ├── clsInputValidate.h
│   ├── clsScreen.h
│   ├── ...
│
├── src/                       # Source files (.cpp)
│   ├── main.cpp
│   ├── clsCurrency.cpp
│   ├── ...
│
├── data/
│   └── Currencies.txt         # Currency database
│
├── README.md                  # This file
└── CURRENCYEXCHANGE.vcxproj   # Build configuration (Visual Studio)
```

---

## 🛠 Requirements
- **C++17** or newer
- **Visual Studio** or any C++ compiler
- Console-based execution

---

## 🚀 How to Build & Run

### Using Visual Studio
1. Open `CURRENCYEXCHANGE.vcxproj` in Visual Studio.
2. Select **Debug** or **Release** mode.
3. Press **F5** to run.

### Using g++ (Command Line)
```bash
g++ src/*.cpp -Iinclude -o CurrencyExchange
./CurrencyExchange
```

---

## 📖 Usage
1. **Find Currency**
   - Enter currency code (e.g., `USD`, `EUR`) or country name.
2. **Currency Calculator**
   - Select two currencies.
   - Enter the amount to convert.
   - View conversion result.
3. **Update Rates**
   - Update the exchange rate of any currency.
4. **List Currencies**
   - View all available currencies in the database.

---

## 📂 Data File Format (`Currencies.txt`)
```
Country|Code|Name|Rate
United States|USD|US Dollar|1.00
Jordan|JOD|Jordanian Dinar|0.709
...
```

---

## 🖼 Example Output
```
Please enter currency1 code:
USD
Please enter currency2 code:
JOD
Enter amount to convert:
100
100 USD = 70.90 JOD
```

---

## 👨‍💻 Author
Developed by [Your Name] — 2025
