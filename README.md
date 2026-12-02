# EX-1: IMPLEMENTATION OF SYMBOL TABLE

**Name:** SRIDHAR C  
**Register Number:** 212225040425  
**Department:** Computer Science and Engineering  
**Date:** 02/11/2026

---

## AIM

To write a C program to implement a symbol table.

## ALGORITHM

1. Start the program.
2. Get the input from the user with the terminating symbol `$`.
3. Allocate memory for the variable using a dynamic memory allocation function.
4. If the next character of the symbol is an operator, then only the memory is allocated.
5. While reading, the input symbol and memory address are inserted into the symbol table.
6. Repeat the steps until the terminating symbol `$` is reached.
7. To search for a variable, enter the variable to be searched. The symbol table is checked for the corresponding variable, and the variable is displayed along with its address if found.
8. Stop the program.

---

## PROGRAM

### C PROGRAM

```c
#include <stdio.h>
#include <ctype.h>
#include <string.h>
#include <stdlib.h>

#define MAX_EXPRESSION_SIZE 100

int main() {
    int i = 0, j = 0, x = 0, n, flag = 0;
    int k;
    char b[MAX_EXPRESSION_SIZE], d[15], c, srch;

    printf("Enter the Expression terminated by $: ");
    while ((c = getchar()) != '$' && i < MAX_EXPRESSION_SIZE - 1) {
        b[i++] = c;
    }
    b[i] = '\0';
    n = i - 1;

    printf("\nGiven Expression: %s\n", b);

    printf("\nSymbol Table\n");
    printf("Symbol\tType\t\tAddress\n");

    for (j = 0; j <= n; j++) {
        c = b[j];
        if (isalpha((unsigned char)c)) {
            int alreadyExists = 0;
            for (k = 0; k < x; k++) {
                if (d[k] == c) {
                    alreadyExists = 1;
                    break;
                }
            }

            if (!alreadyExists) {
                d[x] = c;
                printf("%c\tidentifier\t%p\n", c, (void*)&d[x]);
                x++;
            }
        }
    }

    // Clear input buffer
    while ((c = getchar()) != '\n' && c != EOF);

    printf("\nEnter the symbol to search: ");
    srch = getchar();

    for (i = 0; i < x; i++) {
        if (srch == d[i]) {
            printf("Symbol Found\n");
            flag = 1;
            break;
        }
    }
    if (flag == 0)
        printf("Symbol Not Found\n");

    return 0;
}
```

---

## OUTPUT

### Output 1 – Symbol Table Implementation

![Symbol Table Output 1](https://github.com/user-attachments/assets/5873bcb3-0562-498c-8b93-dab5e1bdee2b)

### Output 2 – Symbol Searching

![Symbol Table Output 2](https://github.com/user-attachments/assets/d3c5eaec-337e-49f0-8654-51a3df9149a3)

---

## RESULT

Thus, the C program to implement a symbol table was successfully executed, and the output was verified.
