# C-ASSIGNMENT-2

# C Programming Lab Programs

---

## **1. Traverse 2D Matrix Until Negative (Using `break`)**

### **Question**
Write a C program to traverse a 2D matrix and print values until a negative number is found using `break`.

### **Code**
```c
#include <stdio.h>
int main() {
    int a[3][3], i, j;
    
    printf("Enter 9 elements:\n");
    for(i = 0; i < 3; i++) {
        for(j = 0; j < 3; j++) {
            scanf("%d", &a[i][j]);
        }
    }

    printf("Matrix elements until negative number:\n");

    for(i = 0; i < 3; i++) {
        for(j = 0; j < 3; j++) {
            if(a[i][j] < 0) {
                break;
            }
            printf("%d ", a[i][j]);
        }
        if(a[i][j] < 0)
            break;
    }

    return 0;
}
```

### **Output**
```
Enter 9 elements:
1 2 3
4 5 -6
7 8 9
Matrix elements until negative number:
1 2 3 4 5
```

---

## **2. Print 1–100 (Skip multiples of 3 & numbers containing 5 using `continue`)**

### **Question**
Write a C program to print numbers from 1 to 100 but skip multiples of 3 and numbers containing digit 5 using `continue`.

### **Code**
```c
#include <stdio.h>
int main() {
    int i, temp;

    for(i = 1; i <= 100; i++) {

        if(i % 3 == 0)
            continue;

        temp = i;
        while(temp > 0) {
            if(temp % 10 == 5)
                break;
            temp /= 10;
        }

        if(temp > 0)
            continue;

        printf("%d ", i);
    }

    return 0;
}
```

### **Output**
```
1 2 4 7 8 11 13 14 16 17 19 ...
```

---

## **3. Division Using `goto` (Error Handling)**

### **Question**
Write a C program to perform division of two numbers using `goto` to handle division by zero and invalid input.

### **Code**
```c
#include <stdio.h>
int main() {
    float a, b;

start:

    printf("Enter two numbers: ");

    if(scanf("%f %f", &a, &b) != 2) {
        printf("Invalid input. Try again.\n");
        while(getchar() != '\n');
        goto start;
    }

    if(b == 0) {
        printf("Division by zero not allowed. Try again.\n");
        goto start;
    }

    printf("Result = %.2f", a / b);

    return 0;
}
```

### **Output**
```
Enter two numbers: 10 0
Division by zero not allowed. Try again.
Enter two numbers: 10 2
Result = 5.00
```

---

## **4. Number Guessing Game (`break`, `return`)**

### **Question**
Write a C program for a number guessing game where the loop continues for wrong guesses, breaks on a correct guess, and exits if the user enters `-1`.

### **Code**
```c
#include <stdio.h>
int main() {
    int guess;
    int number = 7;

    while(1) {
        printf("Enter your guess (-1 to quit): ");
        scanf("%d", &guess);

        if(guess == -1) {
            printf("Game exited.\n");
            return 0;
        }

        if(guess == number) {
            printf("Correct guess!\n");
            break;
        }
        else {
            printf("Wrong guess. Try again.\n");
        }
    }

    return 0;
}
```

### **Output**
```
Enter your guess (-1 to quit): 3
Wrong guess. Try again.
Enter your guess (-1 to quit): 7
Correct guess!
```

---

## **5. Array Control Statements Demo (`continue`, `break`, `return`)**

### **Question**
Write a C program that iterates through an array, skips negative numbers using `continue`, stops at zero using `break`, and exits if a value greater than 100 is found using `return`.

### **Code**
```c
#include <stdio.h>
int main() {
    int a[] = {10, -5, 20, 0, 150, 30};
    int i;

    printf("Processing array:\n");

    for(i = 0; i < 6; i++) {

        if(a[i] < 0) {
            continue;
        }

        if(a[i] == 0) {
            printf("Zero encountered. Stopping.\n");
            break;
        }

        if(a[i] > 100) {
            printf("Value greater than 100 found. Exiting program.\n");
            return 0;
        }

        printf("%d ", a[i]);
    }

    return 0;
}
```

### **Output**
```
Processing array:
10 20 
Zero encountered. Stopping.
```
