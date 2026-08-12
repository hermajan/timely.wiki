# 🇨🇿 Czech Name Days

Located in `src/time/namedays/`, this module provides the calendar dataset and lookup utility for Czech name days (*jmeniny*), mapping every day of the year to traditional Czech names or holidays.

## ☕ Java Implementation (`CzechNameDays.java`)
- `nameDay()`: Returns the name day for the current day.
- `nameDay(int day, int month)`: Returns the name day for a specific day and month. Falls back to today's date if parameters are `0, 0`.
- **Dataset**: Contains arrays for all 12 months (`leden` through `prosinec`) storing name days and national holidays (e.g., *Nový rok*, *Tři králové*, *Den vítězství*, *Štědrý den*).

## 🌐 Web & JavaScript Files
- `czech.js` & `czech.json`: JavaScript dataset and lookup logic.
- `namedays.html`: Interactive web view for checking Czech name days by date.
