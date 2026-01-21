# Matrix-Addition-in-C
A simple C program that demonstrates matrix addition using two-dimensional arrays. This repository is designed for beginners to understand basic matrix operations in C programming.

This repository contains a C program to perform **matrix addition** using two-dimensional arrays.
It adds two matrices of the same order and displays the resultant matrix.

## 🔹 Features
- Uses 2D arrays
- Adds two matrices
- Beginner-friendly C program
- Easy to modify for any matrix size

## 🔹 Source Code
```c
#include <stdio.h>

int main() {
    int a[2][2] = {{1, 2}, {3, 4}};
    int b[2][2] = {{5, 6}, {7, 8}};
    int c[2][2];

    printf("Resultant Matrix:\n");
    for(int i = 0; i < 2; i++) {
        for(int j = 0; j < 2; j++) {
            c[i][j] = a[i][j] + b[i][j];
            printf("%d ", c[i][j]);
        }
        printf("\n");
    }
    return 0;
}
