# Invoice Generator 
A simple, console-based Sales Invoice Generator written in pure Java, using only:

- Variables

- `Scanner` for input

- Arithmetic operators

- `System.out.println()` for formatted output

- No arrays

- No loops

- No methods beyond `main`

This project was designed to mimic a structured invoice format similar to a real business invoice.

## Features
1. Bill To & Ship To Sections

The program prompts the user to enter:

- Name

- Address (Line 1 & Line 2)

- GSTIN

- Contact number

- Email

Both the Bill To and Ship To details are printed in a table-like alignment.

2. Product Entry (7 Items)

The program collects details for seven products, including:

- Product Code

- Product Name

- HSN Code

- Quantity

- Unit Type

- Rate (Price per unit)

- Tax Percentage

For each product, the invoice automatically calculates:
```ini
Amount = Quantity × Rate × (1 + Tax/100)
```
3. Automatic Calculations

After all items are entered, the program computes:

- Total Amount

- Discount (0.6368%)

- Grand Total

4. Fully Formatted Output

The invoice is printed using `String.format()` and `printf()` to resemble a clean professional invoice layout:

- Side-by-side columns

- Padded alignment

- Horizontal separators

- Clear invoice table

## How to Run the Program

1. Make sure Java is installed:
```bash
java -version
```

2. Compile the program:

```bash
javac InvoiceGenerator.java
```

3. Run it:

```bash
java InvoiceGenerator
```

4. Enter the requested details step-by-step in the terminal.

### Sample Output Structure

The generated invoice includes:

- Header line

- Bill To / Ship To information

- Payment Terms

- Itemized product list

- Total, discount, and grand total

### Example output:
![img.png](img.png)