<i id="wiki-icon">🧪</i>
<p id="wiki-perex">Test suite for checking library functions.</p>

The project includes both a robust JUnit test suite for Java classes and equivalent unit tests for JavaScript files located in the `test/` directory, ensuring correctness across date conversions, Easter calculation algorithms, Czech name days lookups, and leap year validation logic.

## 📋 Test Classes

### ☕ Java Tests (JUnit 4)
- **`DateTest.java`**: Located in `test/time/date/DateTest.java`, this JUnit test class contains test cases for the Java class `Date.java`.
- **`EasterTest.java`**: Located in `test/time/easter/EasterTest.java`, this JUnit test class contains test cases for the Java class `Easter.java`.
- **`CzechNameDaysTest.java`**: Located in `test/time/namedays/CzechNameDaysTest.java`, this JUnit test class contains test cases for the Java class `CzechNameDays.java`.
- **`YearTest.java`**: Located in `test/time/year/YearTest.java`, this JUnit test class contains test cases for the Java class `Year.java`.

### 🌐 JavaScript Tests (Node.js)
- **`DateTest.js`**: Located in `test/time/date/DateTest.js`, tests day of week utilities (`date.js`, `week.js`).
- **`EasterTest.js`**: Located in `test/time/easter/EasterTest.js`, tests Oudin's Easter algorithm (`easter.js`).
- **`CzechNameDaysTest.js`**: Located in `test/time/namedays/CzechNameDaysTest.js`, tests Czech name day lookups (`czech.js`, `namedays.js`).
- **`YearTest.js`**: Located in `test/time/year/YearTest.js`, tests leap year calculations (`leapYear.js`).

## 🚀 Running Tests

### ☕ Running Java Tests
The Java test suite can be executed using independent scripts, any Java IDE, or command-line environment configured with JUnit 4:

1. **Using Independent Scripts**:
   - On Windows (PowerShell):
     ```powershell
     .\java-tests.ps1
     ```
   - On Unix/Linux/macOS (Bash):
     ```bash
     ./java-tests.sh
     ```

2. **Integrated Development Environment (IDE)**:
   - Open the project in an IDE such as IntelliJ IDEA or Eclipse.
   - Ensure `src/` is configured as the source directory and `test/` as the test source directory.
   - Ensure JUnit 4 (and required dependencies) is added to the project classpath/module dependencies.
   - Right-click on the `test/` directory or individual test classes (e.g., `DateTest.java`, `EasterTest.java`, `CzechNameDaysTest.java`, `YearTest.java`) and select **Run**.

3. **Command Line**:
   - Compile both source and test files together with JUnit 4 and Hamcrest libraries on the classpath:
     ```bash
     javac -cp "lib/*;src;test" test/time/date/DateTest.java test/time/easter/EasterTest.java test/time/namedays/CzechNameDaysTest.java test/time/year/YearTest.java
     ```
   - Execute the compiled test classes using `org.junit.runner.JUnitCore`:
     ```bash
     java -cp "lib/*;src;test" org.junit.runner.JUnitCore time.date.DateTest time.easter.EasterTest time.namedays.CzechNameDaysTest time.year.YearTest
     ```
     *(Note: Adjust path separators (e.g. `:` instead of `;` on Linux/macOS) and ensure JUnit 4 (`junit.jar`) and Hamcrest (`hamcrest-core.jar`) are placed in the `lib/` directory or specified in your classpath).*

### 🌐 Running JavaScript Tests
JavaScript test dependencies can be installed using npm:
```bash
npm install
```

The JavaScript test suite can then be executed using npm, Composer, or directly via Node.js from the project root directory:

1. **Using npm**:
   ```bash
   npm test
   ```

2. **Using Composer**:
   ```bash
   composer test
   ```

3. **Directly using Node.js**:
   ```bash
   node test/time/year/YearTest.js
   node test/time/easter/EasterTest.js
   node test/time/namedays/CzechNameDaysTest.js
   node test/time/date/DateTest.js
   ```
