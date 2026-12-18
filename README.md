# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |
# Date : 08/12/2026
# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:
#include <stdio.h>

void showNext(int start)          // has a parameter, returns nothing
{
    static float value;           // keeps its value between calls
    static int initialized = 0;   // remembers whether this is the first call

    if (!initialized) {
        value = start;            // first call: begin from the input
        initialized = 1;
    }
    value += 100.25f;             // the same step on every call
    printf("%.2f  ", value);
}

int main(void)
{
    int n;
    printf("Enter input: ");
    scanf("%d", &n);

    for (int i = 0; i < 5; i++)
        showNext(n);

    printf("\n");
    return 0;
}
# Output:
<img width="666" height="87" alt="image" src="https://github.com/user-attachments/assets/0da39023-fe91-4c5a-9da5-17232414c053" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 08/12/2026
# Aim:
  To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare four functions to perform arithmetic operations:  
  - `add(int a, int b)`  
  - `subtract(int a, int b)`  
  - `multiply(int a, int b)`  
  - `divide(int a, int b)`
### Step 4:
  Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.
### Step 5:
  Input two integers from the user (`num1` and `num2`).
### Step 6:
  Display a menu for the user to choose an operation:  
  - Add  
  - Subtract  
  - Multiply  
  - Divide
### Step 7:
  Read the user’s choice.
### Step 8:
  Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user’s choice.  
  - **Step 8.1:** If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.  
  - **Step 8.2:** If the choice is invalid, display an error and terminate.
### Step 9:
  Call the function using the function pointer and store the result in a variable `result`.
### Step 10:
  Display the result.
### Step 11:
  Stop
# Program:
#include <stdio.h>

int add(int a, int b) { return a + b; }
int sub(int a, int b) { return a - b; }
int mul(int a, int b) { return a * b; }

int divide(int a, int b)
{
    if (b == 0) {
        printf("Error: division by zero!\n");
        return 0;
    }
    return a / b;
}

int main(void)
{
    int (*operation[4])(int, int) = { add, sub, mul, divide };
    int a, b, choice;

    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    printf("\nMenu\n1. Addition\n2. Subtraction\n3. Multiplication\n4. Division\n");
    printf("Enter your choice: ");
    scanf("%d", &choice);

    if (choice < 1 || choice > 4) {
        printf("Invalid choice!\n");
        return 1;
    }

    int result = operation[choice - 1](a, b);   // call through the pointer
    printf("Result = %d\n", result);
    return 0;
}
# Output:
<img width="630" height="272" alt="image" src="https://github.com/user-attachments/assets/d6e9c7cc-3c68-4707-ac46-95db11189aa9" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 08/12/2026
# Aim:
  To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure `employee` with the following members:  
  - `eno` (employee number)  
  - `ename` (employee name)  
  - `salary` (employee salary)
### Step 4:
  Declare an array of structures to store details of multiple employees.
### Step 5:
  Input the number of employees, `n`.
### Step 6:
  For each employee (`i = 0` to `n-1`), do the following:  
  - **Step 6.1:** Input employee number.  
  - **Step 6.2:** Input employee name (allow spaces).  
  - **Step 6.3:** Input employee salary.  
  - **Step 6.4 (Optional):** Print the entered details for verification.
### Step 7:
  Initialize a variable `high` with the salary of the first employee.
### Step 8:
  For each employee (`i = 1` to `n-1`), do the following:  
  - **Step 8.1:** Compare employee salary with `high`.  
  - **Step 8.2:** If the salary is greater than `high`, update `high` with this salary.
### Step 9:
  Print the details of employee(s) whose salary matches `high`:  
  - **Step 9.1:** Loop through all employees.  
  - **Step 9.2:** If employee salary equals `high`, print employee number, name, and salary.
### Step 10:
  Stop
# Program:
#include <stdio.h>

struct Employee {
    int   empNo;
    char  name[50];
    float salary;
};

int main(void)
{
    int n;
    printf("Enter number of employees: ");
    scanf("%d", &n);

    struct Employee emp[n];   // array of structures

    for (int i = 0; i < n; i++) {
        printf("\nEmployee %d\n", i + 1);
        printf("Number: ");
        scanf("%d", &emp[i].empNo);
        printf("Name: ");
        scanf(" %[^\n]", emp[i].name);   // leading space skips leftover newline; reads spaces
        printf("Salary: ");
        scanf("%f", &emp[i].salary);
    }

    // Pass 1: find the maximum
    float max = emp[0].salary;
    for (int i = 1; i < n; i++)
        if (emp[i].salary > max)
            max = emp[i].salary;

    // Pass 2: print everyone who has it (handles ties)
    printf("\nEmployee(s) with the highest salary:\n");
    for (int i = 0; i < n; i++)
        if (emp[i].salary == max)
            printf("No: %d, Name: %s, Salary: %.2f\n",
                   emp[i].empNo, emp[i].name, emp[i].salary);

    return 0;
}
# Output:
<img width="647" height="567" alt="image" src="https://github.com/user-attachments/assets/23415efd-168f-4e78-aa7b-eec620f9634a" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 08/12/2026
# Aim:
  To create a C program that uses a structure to store the current date and birth date, and to calculate the person’s present age in years, months, and days by passing the structure as a reference.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure named `date` with members to store:  
  - Current date (`c_date`, `c_month`, `c_year`)  
  - Birth date (`b_date`, `b_month`, `b_year`)  
  - Calculated age (`cal_date`, `cal_month`, `cal_year`)
### Step 4:
  Initialize a structure variable with the current date and birth date values.
### Step 5:
  Pass the structure variable to a function `findAge()` by reference.
### Step 6:
  Inside `findAge()`:  
  - a. Declare an integer array `month[]` to store the number of days in each month.  
  - b. If the birth date is greater than the current date:  
     - Add the number of days of the previous month to the current date.  
     - Decrease the current month by 1.  
  - c. If the birth month is greater than the current month:  
     - Decrease the current year by 1.  
     - Add 12 to the current month.  
  - d. Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.
### Step 7:
  Return the structure pointer containing the calculated age.
### Step 8:
  Display the calculated age (years, months, and days) in the `main` function.
### Step 9:
  Stop
# Program:
#include <stdio.h>

struct Date {
    int day, month, year;
};

void calculateAge(struct Date *dob, struct Date *today)
{
    int years  = today->year  - dob->year;
    int months = today->month - dob->month;
    int days   = today->day   - dob->day;

    if (days < 0) {                 // borrow days from the previous month
        months--;
        int dim[] = {31,28,31,30,31,30,31,31,30,31,30,31};
        int prev = (today->month == 1) ? 12 : today->month - 1;
        int leap = ((today->year % 4 == 0 && today->year % 100 != 0) ||
                    today->year % 400 == 0);
        days += dim[prev - 1] + (prev == 2 && leap);
    }
    if (months < 0) {               // borrow months from the year
        years--;
        months += 12;
    }

    printf("Present age: %d years, %d months, %d days\n", years, months, days);
}

int main(void)
{
    struct Date dob, today;

    printf("Enter date of birth (dd mm yyyy): ");
    scanf("%d %d %d", &dob.day, &dob.month, &dob.year);
    printf("Enter today's date (dd mm yyyy): ");
    scanf("%d %d %d", &today.day, &today.month, &today.year);

    calculateAge(&dob, &today);   // pass addresses, not copies
    return 0;
}
# Output:
<img width="703" height="160" alt="image" src="https://github.com/user-attachments/assets/04ff3f4e-1d60-4a04-bbff-8c2433826760" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 08/12/2026
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:
#include <stdio.h>

union Data {
    int  i;
    char c;
};

int main(void)
{
    union Data d;
    union Data *ptr = &d;   // pointer to the union

    printf("Enter an integer: ");
    scanf("%d", &ptr->i);   // store through the pointer

    printf("As integer  : %d\n", ptr->i);
    printf("As character: %c\n", ptr->c);

    return 0;
}
# Output:
<img width="588" height="140" alt="image" src="https://github.com/user-attachments/assets/beea21b8-fb07-4cd9-91d9-570eb2c7568b" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


