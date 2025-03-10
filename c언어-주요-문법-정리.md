C 언어는 효율적이고 널리 사용되는 프로그래밍 언어입니다. C 언어의 주요 문법을 아래와 같이 정리할 수 있습니다:

### 1. **기본 구조**
C 프로그램은 기본적으로 `main()` 함수에서 시작하며, `return` 문을 통해 종료됩니다. C 프로그램의 구조는 대체로 다음과 같습니다:

```c
#include <stdio.h>  // 헤더 파일 포함

int main() {
    // 프로그램 실행 코드
    printf("Hello, World!\n");  // 화면에 출력
    return 0;  // 프로그램 종료
}
```

### 2. **주석 (Comments)**
주석은 코드에 설명을 추가하는 데 사용됩니다. C 언어에서 주석은 두 가지 방법으로 작성할 수 있습니다:

- 한 줄 주석: `//`
- 여러 줄 주석: `/* */`

```c
// 이것은 한 줄 주석입니다.
printf("Hello, World!\n");  // 출력 문
/* 이것은 여러 줄 주석입니다.
   주석은 여러 줄에 걸쳐 쓸 수 있습니다. */
```

### 3. **변수 선언 및 데이터 타입**
C 언어에서는 변수를 사용하기 전에 반드시 선언해야 합니다. 기본적인 데이터 타입은 다음과 같습니다:

- `int` : 정수형
- `float` : 실수형 (소수점 포함)
- `char` : 문자형
- `double` : 더 높은 정밀도의 실수형
- `void` : 반환값이 없는 함수의 반환 타입

```c
int a = 10;     // 정수형 변수
float b = 3.14; // 실수형 변수
char c = 'A';   // 문자형 변수
double d = 2.718;  // 더블형 변수
```

### 4. **입력과 출력 (I/O)**
C에서 표준 입력 및 출력을 처리하는 함수는 `printf()`와 `scanf()`입니다.

- `printf()` : 출력 함수
- `scanf()` : 입력 함수

```c
#include <stdio.h>

int main() {
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);  // %d는 정수 입력을 받는 형식 지정자
    printf("You entered: %d\n", num);
    return 0;
}
```

### 5. **제어문 (Control Statements)**

#### 1) **조건문**
조건문은 주어진 조건에 따라 프로그램의 흐름을 제어하는 데 사용됩니다.

- `if` : 조건이 참일 때 실행
- `else` : 조건이 거짓일 때 실행
- `else if` : 여러 조건을 검사

```c
int x = 10;
if (x > 5) {
    printf("x는 5보다 큽니다.\n");
} else {
    printf("x는 5보다 작거나 같습니다.\n");
}
```

#### 2) **반복문**
반복문은 주어진 조건에 따라 반복 실행할 수 있는 문입니다.

- `for` : 일정 횟수만큼 반복
- `while` : 조건이 참일 때 반복
- `do-while` : 최소 한 번은 실행하고, 조건이 참일 때 반복

```c
// for 반복문
for (int i = 0; i < 5; i++) {
    printf("%d\n", i);
}

// while 반복문
int i = 0;
while (i < 5) {
    printf("%d\n", i);
    i++;
}

// do-while 반복문
int j = 0;
do {
    printf("%d\n", j);
    j++;
} while (j < 5);
```

### 6. **배열 (Arrays)**
배열은 동일한 데이터 타입의 여러 값을 저장할 수 있는 자료구조입니다.

```c
int arr[5] = {1, 2, 3, 4, 5};  // 정수형 배열 선언 및 초기화
printf("%d\n", arr[2]);  // 배열의 3번째 값 출력 (0부터 인덱스 시작)
```

### 7. **함수 (Functions)**
함수는 특정 작업을 수행하는 코드 블록입니다. 함수를 정의하고 호출할 수 있습니다.

- 함수 정의
- 함수 호출

```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(3, 4);  // 함수 호출
    printf("The result is %d\n", result);
    return 0;
}
```

### 8. **포인터 (Pointers)**
포인터는 변수의 메모리 주소를 저장하는 변수입니다. 포인터를 사용하여 간접적으로 변수에 접근할 수 있습니다.

```c
int a = 10;
int *p = &a;  // a의 주소를 p에 저장
printf("a의 값: %d\n", *p);  // 포인터를 통해 a의 값을 출력
```

### 9. **구조체 (Structures)**
구조체는 여러 다른 타입의 데이터를 하나로 묶어서 관리할 수 있는 데이터 구조입니다.

```c
struct Person {
    char name[50];
    int age;
};

int main() {
    struct Person p1 = {"John", 30};
    printf("Name: %s, Age: %d\n", p1.name, p1.age);
    return 0;
}
```

### 10. **메모리 관리 (Memory Management)**
C에서는 동적으로 메모리를 할당하고 해제하는 기능을 제공합니다. 이를 위해 `malloc()`, `calloc()`, `realloc()`, `free()` 함수를 사용합니다.

- `malloc(size_t size)` : 메모리 할당
- `free(void *ptr)` : 할당된 메모리 해제

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *ptr = (int*)malloc(sizeof(int));  // 동적 메모리 할당
    if (ptr == NULL) {
        printf("메모리 할당 실패\n");
        return 1;
    }
    *ptr = 100;
    printf("할당된 값: %d\n", *ptr);
    free(ptr);  // 메모리 해제
    return 0;
}
```

### 11. **헤더 파일 (Header Files)**
C 언어에서 헤더 파일은 함수나 변수 선언을 포함하는 파일입니다. 예를 들어, `stdio.h`는 입출력 함수들을 포함하는 표준 헤더 파일입니다.

```c
#include <stdio.h>  // 표준 입출력 함수 사용
```

### 12. **비트 연산자 (Bitwise Operators)**
비트 단위로 연산을 수행하는 연산자들입니다. C 언어에서 비트 연산자는 다음과 같습니다:

- `&` : 비트 AND
- `|` : 비트 OR
- `^` : 비트 XOR
- `~` : 비트 NOT
- `<<` : 왼쪽 시프트
- `>>` : 오른쪽 시프트

```c
int x = 5, y = 3;
int result = x & y;  // 비트 AND
```

---

위의 문법들은 C 언어의 핵심적인 요소들입니다. C 언어는 상대적으로 간단한 문법을 가지고 있지만, 다양한 기능을 통해 복잡한 시스템을 구현할 수 있습니다.