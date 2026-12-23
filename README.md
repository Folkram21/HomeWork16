<h1>Домашнее задание по теме 16. Динамический массив</>

<h2>Задача - Новый массив d0, d1, d2, ..., в котором были бы записаны значения
элементов массива b0, b1, ..., bn, расположенных после последнего
отрицательного элемента и первые 5 элементов массива а0, а1, а2, ..., an.</h2>

<h2>Блок-схема:</h2>
<h3>Функция main()</h3>
<img width="570" height="1640" alt="diagram (25)" src="https://github.com/user-attachments/assets/86bbf5d0-469c-41e9-bd55-8fc7cf53add9" />

<h2>Код:</h2>

```c
﻿﻿#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <locale.h>

int put_elements(double* ptr_arr, int size);

int main() {
    setlocale(LC_CTYPE, "RUS");

    double* a, * b, * d;
    int n, i, last_neg = -1, cnt = 0;

    printf("Введите размер массивов a и b -> ");
    if (scanf("%d", &n) != 1 || n <= 0) {
        printf("Ошибка размера\n");
        return 1;
    }

    a = (double*)malloc(n * sizeof(double));
    b = (double*)malloc(n * sizeof(double));
    if (!a || !b) { 
        puts("error"); 
        return -1; 
    }

    srand(time(0));
    for (i = 0; i < n; i++) {
        a[i] = -1.0 + 2.0 * rand() / RAND_MAX;
        b[i] = -1.0 + 2.0 * rand() / RAND_MAX;
    }

    printf("\nМассив a:\n"); put_elements(a, n);
    printf("Массив b:\n"); put_elements(b, n);

    // ищем индекс последнего отрицательного в b
    for (i = 0; i < n; i++)
        if (b[i] < 0) 
            last_neg = i;

    // элементов b после последнего отрицательного
    int after_neg;
    if (last_neg == -1)
        after_neg = 0;
    else
        after_neg = n - last_neg - 1;

    // первые 5 из a (или меньше, если n < 5)
    int first_a;
    if (n < 5)
        first_a = n;
    else
        first_a = 5;

    d = (double*)malloc((after_neg + first_a) * sizeof(double));
    if (!d) { 
        puts("error"); 
        free(a); 
        free(b); 
        return -1; 
    }

    // заполняем d: сначала хвост b, потом первые 5 из a
    if (last_neg != -1)
        for (i = last_neg + 1; i < n; i++)
            d[cnt++] = b[i];

    for (i = 0; i < first_a; i++)
        d[cnt++] = a[i];

    printf("\nНовый массив d (%d элементов):\n", cnt);
    put_elements(d, cnt);

    free(a); 
    free(b); 
    free(d);
    return 0;
}

int put_elements(double* ptr_arr, int size) {
    for (int i = 0; i < size; i++)
        printf("%8.2f", ptr_arr[i]);
    printf("\n");
    return 0;
}
```


