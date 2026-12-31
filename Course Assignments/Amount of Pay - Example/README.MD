# Weekly Wage Calculator

## Overview

This program is a simple weekly wage calculator written in C. It calculates an employee's weekly gross pay, income tax deductions and net earnings based on the number of hours worked, which is entered by the user through the terminal console.

The program demonstrates the use of conditional statements, arithmetic operations, variables and constants to control program flow and perform calculations.

The calculator uses a basic hourly rate of $12.00 for the first 40 hours worked. Any additional hours are treated as overtime and paid at 1.5 times the basic hourly rate ($18.00).

Income tax is calculated using three progressive tax bands, each with its own earnings threshold and tax percentage:

- **Tax Band 1:** The first $300.00 of gross pay is taxed at 15%.
- **Tax Band 2:** The next $150.00 of gross pay is taxed at 20%.
- **Tax Band 3:** Any gross pay exceeding $450.00 is taxed at 25%.

The program produces a detailed breakdown of the calculations, displaying basic and overtime pay, taxable income across each tax band, individual tax deductions, total income tax and final net earnings.

## Challenge Objectives

- Create a program that calculates weekly wages based on the number of hours worked.
- Accept user input through the terminal console.
- Validate that the number of hours worked is a positive whole number.
- Define and initialise constants for hourly rates, overtime thresholds and income tax bands.
- Calculate basic pay for the first 40 hours worked.
- Calculate overtime pay for any hours exceeding the 40-hour threshold.
- Calculate total gross pay by combining basic and overtime earnings.
- Implement a progressive income tax calculation using three separate tax bands.
- Calculate the taxable income applicable to each tax band.
- Calculate the income tax deduction for each individual tax band.
- Calculate total income tax deductions.
- Calculate net earnings after income tax has been deducted.
- Produce a detailed report of the calculated values using formatted console output.
- Use conditional statements and the ternary conditional operator to control program flow and calculations.

## Technologies Used

- **C** – The programming language used to implement the weekly wage calculator.
- **Standard Input/Output Library (`stdio.h`)** – Used for terminal input and output through `scanf()` and `printf()`.
- **Standard Library (`stdlib.h`)** – Included as part of the program's standard C library headers.
- **Constants** – Used to define hourly rates, working-hour thresholds and tax percentages.
- **Conditional Statements** – Used to determine basic and overtime hours and calculate taxable income across the different tax bands.
- **Ternary Conditional Operator** – Used to determine the number of hours eligible for basic and overtime rates.
- **Arithmetic Operations** – Used to calculate gross pay, tax deductions and net earnings.
- **Variables and Data Types** – Uses `unsigned int` for hours worked and `double` for monetary values and calculations.
- **Formatted Console Output** – Uses `printf()` format specifiers to display calculated values to two decimal places.

## Example Output

The following example demonstrates a calculation for an employee who has worked 45 hours during the week.

```text
Enter the number of hours worked as a whole number: 45
Hours worked = 45
Basic rate = 12.00
Overtime rate = 18.00
Hours at basic rate = 40
Hours at overtime rate = 5
Total Gross Basic Pay = 480.00
Total Gross Overtime Pay = 90.00
Total Gross Pay = 570.00
Taxable income at Band 1 = 300.00
Taxable income at Band 2 = 150.00
Taxable income at Band 3 = 120.00
Total taxable income = 570.00
Tax rate at band 1 = 15%
Tax rate at band 2 = 20%
Tax rate at band 3 = 25%
Income tax at Band 1 = 45.00
Income tax at Band 2 = 30.00
Income tax at Band 3 = 30.00
Total income tax = 105.00
Earnings at Band 1 = 255.00
Earnings at Band 2 = 120.00
Earnings at Band 3 = 90.00
Total earnings = 465.00
```



## Learning Outcomes

This exercise demonstrates several fundamental C programming concepts:
- **Program Flow Control** – Using `if` and `else` statements to control which sections of code execute based on user input and calculated values.
- **Conditional Operators** – Using the ternary operator to simplify decisions when assigning basic and overtime hours.
- **User Input** – Accepting numerical input from the user through the terminal using `scanf()`.
- **Constants and Variables** – Defining fixed values using `const` and storing calculated results in appropriately typed variables.
- **Arithmetic Operations** – Performing calculations involving multiplication, addition and subtraction.
- **Progressive Tax Calculations** – Applying different tax rates to separate portions of gross income rather than applying a single rate to the entire amount.
- **Data Types and Type Casting** – Using `unsigned int` and `double` to represent different types of data and explicitly converting values where necessary.
- **Formatted Output** – Using `printf()` format specifiers to display numerical results with appropriate decimal precision.
- **Code Organisation** – Breaking a calculation into smaller logical stages, making the program easier to follow and understand.



##Reflection

This exercise provided an opportunity to apply fundamental C programming concepts to a practical calculation involving weekly wages, overtime and progressive income taxation.

One of the more interesting aspects of the exercise was implementing the three tax bands. Rather than applying a single tax percentage to the employee's entire gross pay, the program separates earnings into individual taxable portions. Each portion is then taxed at its corresponding rate before the deductions are combined to calculate the total income tax.

The exercise also reinforced the use of conditional statements and the ternary conditional operator to determine how many hours qualify for the basic and overtime rates.

Another important aspect was the use of constants to define the hourly rates, working-hour thresholds and tax percentages. This makes the calculations easier to understand and allows the underlying values to be changed without having to modify the calculation logic throughout the program.

Finally, producing a detailed breakdown of the calculations helped reinforce the importance of separating intermediate calculations into individual variables. This makes it easier to understand how the final net earnings figure is derived and provides greater transparency when reviewing the program's output.

Overall, this exercise strengthened my understanding of controlling program flow, performing conditional calculations and working with numerical data in C.



## Course

C Programming For Beginners - Master the C Language
https://www.udemy.com/course/c-programming-for-beginners-/



## Additional Information

This Readme file was generated using OpenAI ChatGPT 6.
