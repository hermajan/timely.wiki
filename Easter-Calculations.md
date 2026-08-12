# 🐰 Easter Calculations

Located in `src/time/easter/Easter.java`, the project provides classical mathematical algorithms to calculate the date of Easter Sunday.

## 🧮 Algorithms Implemented

1. **Butcher's Algorithm (`easterSundayButcher`)**
   - Calculates Easter Sunday in the **Gregorian calendar** using Butcher's explicit formula.
   - Input: `int year`
   - Output: `int[]` in format `[day, month, year]`

2. **Oudin's Algorithm (`easterSundayOudin`)**
   - Alternative astronomical/mathematical method for calculating Easter Sunday in the **Gregorian calendar**.
   - Input: `int year`
   - Output: `int[]` in format `[day, month, year]`

3. **Meeus's Algorithm (`easterSundayMeeus`)**
   - Calculates Easter Sunday in the **Julian calendar**.
   - Input: `int year`
   - Output: `int[]` in format `[day, month, year]`

## 🌐 Associated Web Files
- `easter.html` & `easter.js`: Interactive web interface for calculating and displaying Easter dates.
