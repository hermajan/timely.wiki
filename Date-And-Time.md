<i id="wiki-icon">🗓️</i>
<p id="wiki-perex">Core date, time and calendar conversion utilities implemented in PHP and Java.</p>

## 🐘 PHP Time Helper (`Time.php`)
Located in `src/time/Time.php`, provides basic time and date formatting functions:
- `datePHP()`: Returns current date in `d.m.Y` format.
- `timePHP()`: Returns current time in `H:i:s` format.

## 🔄 Calendar Conversions (`Date.java`)
Located in `src/time/date/Date.java`, handles conversions between Gregorian and Julian calendar systems:
- `gregorianToJulian(int day, int month, int year)`: Converts a Gregorian calendar date to Julian calendar date, returning `[day, month, year]`.
- `julianToGregorian(int day, int month, int year)`: Converts a Julian calendar date to Gregorian calendar date, returning `[day, month, year]`.

## ⏳ Year & Leap Year Calculations (`Year.java` & `leapYear.js`)
Located in `src/time/year/`, handles year-related logic:
- `leapYear(int year)`: Determines whether a given year is a leap year.
- `leapYear.js`: JavaScript utility for leap year calculations.
- `year.html`: Interactive year/leap year view.
