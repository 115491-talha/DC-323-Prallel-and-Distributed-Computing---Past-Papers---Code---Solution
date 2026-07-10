
---

# DC-323 Spring 2023

---

## Question: 1

> **What will be the output of the following program? assuming there are 4 threads.**

```cpp
#include <chrono>
#include <iostream>
using namespace std;

int main(void) {
    int A = 3; 
    int B;

    #pragma omp parallel for firstprivate(A), lastprivate(B)
    for (int i = 1; i <= 3; i++) {
        if (i % 2 == 1)
        {
            A *= i;
            B = A;
        }
    }
    cout << A << "," << B << endl;
}
```

### The Output

```text
3,9
```

### Explanation & Key Concepts

The behavior of this program depends entirely on how OpenMP handles the variables `A` and `B` using the `firstprivate` and `lastprivate` clauses:

#### 1. The `firstprivate(A)` Clause

* **Concept:** This clause creates a private copy of the variable `A` for each thread and initializes it with the value `A` had right before entering the parallel loop (`3`).
* **Effect:** Any modifications made to `A` inside the loop are done on the individual threads' private copies. The original variable `A` outside the parallel region remains completely untouched.
* **Result for A:** When the parallel loop finishes, the outer `A` still holds its initial value: **`3`**.

#### 2. The `lastprivate(B)` Clause

* **Concept:** This clause creates a private copy of `B` for each thread. When the loop terminates, the value of the private copy from the **sequentially last iteration** of the loop is copied back to the original outer variable `B`.
* **Effect:** The sequentially last iteration of this loop is **`i = 3`**. Let's trace what happens during this specific iteration:
* The thread executing `i = 3` starts with its own private copy of `A` (initialized to `3`).
* It evaluates the condition: `if (3 % 2 == 1)`, which is **true**.
* It executes `A *= i;` $\rightarrow$ private `A` becomes $3 \times 3 =$ **`9`**.
* It executes `B = A;` $\rightarrow$ private `B` becomes **`9`**.


* **Result for B:** Because `i = 3` is the final sequential iteration, its thread's private value of `B` (`9`) is written back to the outer `B`. Thus, outer `B` becomes **`9`**.

---

## Question: 2

> **Assume that there are four threads in the system. How many threads will execute line number 11 in the following code?**

```cpp
#include <omp.h>
#include <iostream>
using namespace std;
int main(int argc, char* argv[])
{
    int i, j, low = 0, high = 4;

    #pragma omp for
    for (j = low; j < high; j++)
    {
        cout << omp_get_thread_num() << endl;
    }
}
```


### The Answer

**1 thread** (specifically, just the main/master thread).

---

### The Explanation & Concept

At first glance, it looks like a parallel OpenMP loop that would split the 4 iterations across the 4 available threads. However, there is a critical OpenMP syntax mistake here that changes how the program executes:

1. **Missing a Parallel Region:** The directive used on line 8 is `#pragma omp for`. In OpenMP, the `for` directive alone does *not* create a team of parallel threads. It only instructs the compiler to distribute loop iterations among an *already existing* parallel team.
2. **The Missing Pragma:**
To actually spawn threads, you need a parallel region, typically created using `#pragma omp parallel`. Without it (or without using the combined `#pragma omp parallel for`), the code runs in a single-threaded, sequential context.
3. **Orphaned Directive Behavior:**
Because `#pragma omp for` is invoked outside of an active parallel region, it is treated as an "orphaned" work-sharing construct. Under standard OpenMP rules, when a work-sharing construct is encountered outside a parallel region, it is executed by a team consisting of **only the master thread**.

### Summary of Execution

* The loop runs sequentially from `j = 0` to `j = 3` (4 iterations).
* Only the master thread (Thread 0) executes the sequential code.
* Therefore, **only 1 thread** ever reaches and executes line 11.

---
