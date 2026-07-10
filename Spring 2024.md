
---

# DC-323 Spring 2024

---

## Question: 1

> **Consider the following code with 3 processors. What will the processor with rank 2 get after scatter operation?**

```cpp
#include <mpi.h>
#include <stdio.h>
#include <stdlib.h>
#include <cmath>
int main(int argc, char* argv[])
{
    int rank, size;
    MPI_Init(&argc, &argv);
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);
    int buffer[7] = { 10, 4, 11, 52, 6, 70, 73 };
    int counts[3] = { 3, 2, 5 };
    int displacements[3] = { 1, 2, 0 };
    int* RecBuff = (int*)malloc(sizeof(int) * counts[rank]);
    MPI_Scatterv(buffer, counts, displacements, MPI_INT, RecBuff, counts[rank], MPI_INT, 0, MPI_COMM_WORLD);
    MPI_Finalize();
    return 0;
}
```

### Solution

To find out what the processor with **rank 2** will receive, let's break down how the `MPI_Scatterv` function works using the values defined in the code.

### The Short Answer

The processor with **rank 2** will receive an array containing **5 elements**:


$$\{10, 4, 11, 52, 6\}$$

### Step-by-Step Explanation

`MPI_Scatterv` allows you to scatter varying amounts of data to each processor from a root processor (rank 0). It relies on three primary arrays to distribute the data: the source data (`buffer`), the number of elements to send (`counts`), and the starting index for each processor (`displacements`).

Here is how the data is configured in the code for each rank:

#### 1. Identify the Target Processor's Parameters

We need to look at the arrays at index `2` because we are looking for **rank 2**:

* **`counts[2]`** $= 5$: This means rank 2 will receive exactly **5 elements**.
* **`displacements[2]`** $= 0$: This means the data for rank 2 starts at index **0** of the source `buffer`.

#### 2. Trace the Source Buffer

The source data array is:

```cpp
int buffer[7] = { 10, 4, 11, 52, 6, 70, 73 };
```

Indices of this array:

* Index `0`: `10`
* Index `1`: `4`
* Index `2`: `11`
* Index `3`: `52`
* Index `4`: `6`
* Index `5`: `70`
* Index `6`: `73`

#### 3. Extract the Data

Since the displacement for rank 2 is `0`, we start collecting elements right from the beginning (index 0) of `buffer`. Because its count is `5`, we take the first 5 elements:

* Elements at indices `0, 1, 2, 3, 4` $\rightarrow$ **`10, 4, 11, 52, 6`**

---

### Summary of All Processors (For Context)

To see how the entire buffer is carved up:

* **Rank 0:** Starts at displacement `1`, takes `3` elements $\rightarrow$ $\{4, 11, 52\}$
* **Rank 1:** Starts at displacement `2`, takes `2` elements $\rightarrow$ $\{11, 52\}$
* **Rank 2:** Starts at displacement `0`, takes `5` elements $\rightarrow$ $\{10, 4, 11, 52, 6\}$

> **Note:** In `MPI_Scatterv`, overlapping displacements are perfectly legal, which is why multiple ranks can receive some of the same data elements!

---
