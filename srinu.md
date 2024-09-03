### Welcome to the srinu wiki!

Here's a C program that attempts to divide two numbers but contains a bug:

c
Copy code
#include <stdio.h>

int main() {
    int a = 10;
    int b = 0;  // Bug: Division by zero
    int result = a / b;

    printf("Result: %d\n", result);

    return 0;
}
Explanation of the Bug:
The variable b is set to 0. The program then attempts to divide a by b (a / b), which results in a division by zero. Division by zero is undefined behavior in C and will cause a runtime error (typically a crash).# 