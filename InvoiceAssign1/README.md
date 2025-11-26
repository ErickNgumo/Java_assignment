# Invoice Generator
A simple Java program that prints a formatted sales invoice directly to the console using only System.out.println() statements.

This program demonstrates:

- Basic Java output formatting

- Use of ASCII tables

- Structured invoice layout with customer, shipping, and product details

- No variables, no input, and no calculations — all values are hard-coded

## What the Program Does

When run, the program displays:

#### Billing & Shipping Information

Includes customer name, address, GSTIN, contact, and email.

#### Payment Terms

Shows due date and payment conditions.

#### Itemized Product Table

Contains:

- Serial number

- Product code

- Product name

- HSN code

- Quantity

- Units

- Rate

- Tax

- Total amount

#### Summary Section

Displays total, discount, and grand total.

## How to Run

Compile the file:

```bash
javac invoice.java
```

Run the program:

```bash
java invoice
```

The invoice will be displayed in the console.
### Example Output
![img.png](img.png)