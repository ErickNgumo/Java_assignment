### Student Report Generator

A console-based student marksheet generator written in pure Java. This program collects student information and exam scores for multiple units and prints a formatted academic report.

It is built using only:

- Variables

- `Scanner` for user input

- Arithmetic operations

- `System.out.println()` for output

- No arrays

- No loops

- No methods beyond main
 
## Features
1. Student Information

The program collects basic information for each student:

- Registration Number

- Full Name

2. Unit Scores

The program collects marks for seven units per student:

- CCS 2211

- CCS 2212

- CCS 2213

- CCS 2214

- CCS 2215

- CCS 2216

- CCS 2217

It calculates automatically:

- Total Score = Sum of all units

- Average Score = Total ÷ 7

3. Multiple Students

The program is set to handle five students.
Each student’s data is collected sequentially.

4. Formatted Output

The program prints a professional-looking marksheet with:

- University header

- Department and academic year

- Unit-wise marks table

- Total and average for each student

## How to Run

1. Make sure Java is installed:

```bash
java -version
```

2. Compile the program:

```bash
javac StudentReport.java
```

3. Run it:

```bash
java StudentReport
```

4. Enter student details and unit scores as prompted.
### Example Output
![img.png](img.png)