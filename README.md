# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:#include <stdio.h>

int main() {
    // 1. Integer Literals (Decimal, Octal, Hexadecimal)
    int decimalLit = 42;          // Base 10
    int octalLit = 052;           // Base 8 (starts with 0) -> equals 42
    int hexLit = 0x2A;            // Base 16 (starts with 0x) -> equals 42

    // 2. Floating-Point Literals (Standard and Exponential/Scientific)
    float floatLit = 3.14f;       // 'f' suffix specifies float instead of double
    double expLit = 2.5e3;        // 2.5 * 10^3 = 2500.0

    // 3. Character Literals (Single quotes)
    char charLit = 'A';           // Standard character
    char escapeLit = '\n';        // Escape sequence character (newline)

    // 4. String Literals (Double quotes, automatically null-terminated '\0')
    char stringLit[] = "Hello, C Programming!";

    // Printing all literals
    printf("--- Integer Literals ---\n");
    printf("Decimal: %d\n", decimalLit);
    printf("Octal (052 in decimal): %d\n", octalLit);
    printf("Hexadecimal (0x2A in decimal): %d\n\n", hexLit);

    printf("--- Floating-Point Literals ---\n");
    printf("Float: %.2f\n", floatLit);
    printf("Exponential (2.5e3): %.1lf\n\n", expLit);

    printf("--- Character Literals ---\n");
    printf("Character: %c\n", charLit);
    printf("Using newline escape literal:%cNext line started!\n\n", escapeLit);

    printf("--- String Literal ---\n");
    printf("String: %s\n", stringLit);

    return 0;
}

# Output:<img width="1791" height="866" alt="image" src="https://github.com/user-attachments/assets/829b1818-50d6-468a-9b55-3052768ff155" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:2
  Build a C program to display the value of a macro constant and a constant variable.
# Date : 
# Aim:
  To build a C program that demonstrates the use of macro constants and constant variables.
# Algorithm:
### Step 1:
  Start  
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Define a macro constant `PI` with value `3.14159` using `#define`.
### Step 4: 
   Inside `main()`:
   
   4.1 Declare a constant integer variable `DAYS`
   
   4.2 Initialize it with the value `7`
   
### Step 5:  
  Use `printf()` to display the values of `PI` and `DAYS`.     
### Step 6:  
  Stop
# Program:#include <stdio.h>

#define MAX_SCORE 100

int main() {
    const float PI = 3.14f;

    printf("Macro Constant (MAX_SCORE): %d\n", MAX_SCORE);
    printf("Constant Variable (PI): %.2f\n", PI);

    return 0;
}

# Output:<img width="1810" height="775" alt="image" src="https://github.com/user-attachments/assets/3914d51d-5775-4462-9d4a-d7cf8a8e9e2d" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().
# Date : 
# Aim:
  To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside main(), declare and initialize variables of types int, float, double, and char.
### Step 4: 
   Display their values using printf().
### Step 5:    
   Stop
# Program:
#include <stdio.h>

int main() {
    int integerVal = 42;
    float floatVal = 3.14f;
    double doubleVal = 123.456789;
    char charVal = 'A';

    printf("Integer value: %d\n", integerVal);
    printf("Float value: %f\n", floatVal);
    printf("Double value: %lf\n", doubleVal);
    printf("Character value: %c\n", charVal);

    return 0;
}

# Output:<img width="1412" height="417" alt="image" src="https://github.com/user-attachments/assets/efde8424-4648-456c-bf8a-84ccfe06c7ae" />

# Result: 

# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:4
  Build a C program to perform arithmetic and bitwise operations on two integers entered by the user. The program should display: Arithmetic operations: addition, subtraction, multiplication, division, and remainder. Bitwise operations: AND, OR, XOR, left shift, right shift, and NOT.
# Date : 
# Aim:
  To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two integer variables a and b.
### Step 4: 
   Prompt the user to enter two integers and read the input using scanf().
### Step 5:    
   Perform arithmetic operations on a and b:
   #### Sum (a + b)
   #### Difference (a - b)
   #### Product (a * b)
   #### Quotient (a / b)
   #### Remainder (a % b)
### Step 6: 
  Perform bitwise operations on a and b:
  #### AND (a &amp; b)
  #### OR (a | b)
  #### XOR (a ^ b)
  #### Left shift (a << b)
  #### Right shift (a >> b)
  #### Bitwise NOT of a (~a) and b (~b)
### Step 7:   
  Display the results of all operations using printf().
### Step 8:   
  Stop
# Program:#include <stdio.h>

int main() {
    int a, b;

    printf("Enter two integers: ");
    scanf("%d %d", &a, &b);

    printf("\n--- Arithmetic Operations ---\n");
    printf("Addition (%d + %d) = %d\n", a, b, a + b);
    printf("Subtraction (%d - %d) = %d\n", a, b, a - b);
    printf("Multiplication (%d * %d) = %d\n", a, b, a * b);

    if (b != 0) {
        printf("Division (%d / %d) = %d\n", a, b, a / b);
        printf("Remainder (%d %% %d) = %d\n", a, b, a % b);
    } else {
        printf("Division and Remainder: Undefined (division by zero)\n");
    }

    printf("\n--- Bitwise Operations ---\n");
    printf("Bitwise AND (%d & %d) = %d\n", a, b, a & b);
    printf("Bitwise OR (%d | %d) = %d\n", a, b, a | b);
    printf("Bitwise XOR (%d ^ %d) = %d\n", a, b, a ^ b);
    printf("Left Shift (%d << 1) = %d\n", a, a << 1);
    printf("Right Shift (%d >> 1) = %d\n", a, a >> 1);
    printf("Bitwise NOT (~%d) = %d\n", a, ~a);
    printf("Bitwise NOT (~%d) = %d\n", b, ~b);

    return 0;
}

# Output:<img width="1712" height="812" alt="image" src="https://github.com/user-attachments/assets/37d423e4-0b4c-46c2-a48a-240306ac7820" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:5
  Develop a C program to check whether a given character is a vowel, consonant, digit, or special symbol using the ternary operator.
# Date : 
# Aim:
  To develop and implement a C program that classifies a character as a vowel, consonant, digit, or special symbol using the ternary operator.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Input a character ch from the user.
### Step 4: 
   Check if ch is a digit ('0' to '9').
   
   If true → Print "Digit" → Go to Step 8.
   
   If false → Go to Step 5.
   
### Step 5:    
   Check if ch is an alphabet letter ('A' - 'Z' or 'a' – 'z').
   
   If true → Go to Step 6.
   
   If false → Go to Step 7.
   
### Step 6: 
   Check if ch is a vowel (a, e, i, o, u or A, E, I, O, U).
   
   If true → Print "Vowel" → Go to Step 8.
   
   If false → Print "Consonant" → Go to Step 8.
   
### Step 7:   
   Print "Special Symbol".
### Step 8:   
  Stop
# Program:#include <stdio.h>

int main() {
    char ch;

    printf("Enter a character: ");
    scanf(" %c", &ch);

    ((ch >= 'a' && ch <= 'z') || (ch >= 'A' && ch <= 'Z')) ? (
        (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u' ||
         ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U')
        ? printf("%c is a Vowel.\n", ch)
        : printf("%c is a Consonant.\n", ch)
    ) : (
        (ch >= '0' && ch <= '9')
        ? printf("%c is a Digit.\n", ch)
        : printf("%c is a Special Symbol.\n", ch)
    );

    return 0;
}

# Output:<img width="1532" height="552" alt="image" src="https://github.com/user-attachments/assets/7dc9b153-dcd7-4121-91c1-c4637cdc304e" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


