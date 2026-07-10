
---

# DC-323 Spring 2025

---

## Question: 1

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

### Solution

**Exactly 1 thread** (specifically, the master thread / thread 0) will execute line number 11.

### Explanation & Key Concept

This is a classic OpenMP trick question designed to test your understanding of how parallel regions are initialized!

#### 1. The Missing `#pragma omp parallel` Directive

In OpenMP, a `#pragma omp for` directive only distributes loop iterations among an *already existing* team of parallel threads. It does **not** create a parallel team by itself.

To actually create a team of 4 threads and run a loop in parallel, you must combine it with a `parallel` directive, like this:

```cpp
#pragma omp parallel for // Correct way to spawn threads and split a loop
```

#### 2. Serial Execution

Because this code only has `#pragma omp for` without the `parallel` keyword (or an enclosing `#pragma omp parallel` region block), OpenMP ignores the work-sharing distribution.

As a result:

* The program executes completely in **serial** mode.
* Only the single initial master thread (Thread 0) runs this section of the program.
* The master thread runs all 4 iterations of the loop sequentially, executing line 11 four times on its own.

Therefore, even though there are four threads available in the system overall, **only 1 thread** actually executes the code on line 11.

---
