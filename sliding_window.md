# Sliding Window Algorithm

##  What is the Sliding Window Algorithm?
The **Sliding Window Algorithm** is an efficient technique used to process **contiguous subarrays or substrings** of a given size or condition.

Instead of recalculating everything again and again, we **reuse previous work** by sliding a window over the data.

The Sliding Window algorithm is an optimization technique used to **reduce the time complexity** of problems involving arrays or strings. Instead of using nested loops ($O(n^2)$), we use a "window" that moves over the data in a single pass ($O(n)$).

**Why use it?**
- Reduces time complexity
- Avoids unnecessary nested loops
- Makes code clean and efficient

---

##  Types of Sliding Window
There are **two main types**:
1. **Fixed Size Sliding Window**
2. **Variable Size Sliding Window**

---

##  Fixed Size Sliding Window 
In this type:
- The window size is **constant**
- We slide the window **one step at a time**
- Used when the problem asks for **k consecutive elements**

**Common use cases**
- Maximum / minimum sum of `k` elements
- Average of `k` elements

---

##  Example: Maximum Sum of K Consecutive Elements

**Problem**
- `k = 3`
- Array: `[2,1,5,1,3,2,7,4]`
- **Output = 13** - subarray `[2,7,4]`

### How it works (Intuition)
1. Create a window of size `k`
2. Add the first `k` elements
3. Slide the window:
   - Remove the left element
   - Add the new right element
4. Track the maximum sum

### Step-by-step
```
[2,1,5] → sum = 8
[1,5,1] → sum = 7
[5,1,3] → sum = 9
[1,3,2] → sum = 6
[3,2,7] → sum = 12
[2,7,4] → sum = 13 
```

<details>
<summary><b>Python Code (Click to expand)</b></summary>

```python
def max_sum_k(arr, k):
    window_sum = sum(arr[:k])
    max_sum = window_sum

    for i in range(k, len(arr)):
        window_sum += arr[i]      # add next element
        window_sum -= arr[i - k]  # remove left element
        max_sum = max(max_sum, window_sum)

    return max_sum

print(max_sum_k([2,1,5,1,3,2,7,4], 3))  # Output: 13
```
</details>

---

## 5. Variable Size Sliding Window (Brief Intro)
In this type:
- The window size **changes dynamically**
- We expand or shrink the window based on a **condition**
- Used when size is **not fixed**

**Common use cases**
- Smallest subarray with a given sum
- Longest substring with constraints

---

## 6. Example: Smallest Subarray with Sum ≥ Target

**Problem**
- `target = 7`
- Array: `[2,3,1,2,4,3]`
- **Answer = 2** (subarray `[4,3]`)

### How it works (Intuition)
1. Expand the window until sum ≥ target
2. Try shrinking from the left to find the **smallest size**
3. Repeat until the end

### Step-by-step
```
[2,3,1,2] → sum = 8 → size = 4
[3,1,2] → sum = 6 #sum is less than the target
[1,2,4] → sum = 7 → size = 3
[4,3] → sum = 7 → size = 2 #sum is greater than or equal to the target
```

<details>
<summary><b>Python Code (Click to expand)</b></summary>

```python
def smallest_subarray(target, arr):
    window_sum = 0
    min_length = float('inf')
    left = 0

    for right in range(len(arr)):
        window_sum += arr[right]

        while window_sum >= target:
            min_length = min(min_length, right - left + 1)
            window_sum -= arr[left]
            left += 1

    return min_length

print(smallest_subarray(7, [2,3,1,2,4,3]))  # Output: 2
```
</details>

---

## 7. Summary
- **Fixed Window** → size is known
- **Variable Window** → size depends on condition
- Sliding Window turns **O(n²)** problems into **O(n)**
