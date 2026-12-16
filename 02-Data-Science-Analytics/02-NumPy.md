# NumPy

- Designed for fast numerical computing
- The fundamental package for scientific computing with Python

## Features

1. Powerful N-dimensional arrays
2. Numerical computing tools
3. Open source
4. Interoperable
5. Performant: the core of NumPy is well-optimized C code
6. Easy to use

| Python list | NumPy array |
|---|---|
| Flexible | Homogeneous |
| Slow | Fast |
| Heterogeneous | Optimised with C |

## Import NumPy

```python
import numpy as np
```

## NumPy Array

The main object in NumPy is the `ndarray` (N-dimensional array).

### 1D Array

```python
arr = np.array([10, 20, 30, 40])
print(arr)  # [10 20 30 40]
```

### 2D Array

```python
arr = np.array([[1, 2, 3],
                [4, 5, 6]])
print(arr)
# [[1 2 3]
#  [4 5 6]]
```

### Data Types in Arrays

```python
arr = np.array([1, 2, 3, 4, 5])
print(arr, type(arr), arr.dtype)
# [1 2 3 4 5] <class 'numpy.ndarray'> int64

arr2 = np.array([1, 2, 3, 4, 5, "prime"])
print(arr2, type(arr2), arr2.dtype)
# ['1' '2' '3' '4' '5' 'prime'] <class 'numpy.ndarray'> <U21
```

---

## Array Attributes and Special Functions

### 1. Array Creation

| Function | Description |
|---|---|
| `np.arange()` | Numbers within a range |
| `np.linspace()` | Evenly spaced numbers between two values |
| `np.zeros()` | Array filled with zeros |
| `np.ones()` | Array filled with ones |
| `np.full()` | Array filled with a specific value |
| `np.eye()` | Identity matrix |

```python
print(np.arange(1, 10, 2))    # [1 3 5 7 9]
print(np.linspace(0, 10, 5))  # [ 0.   2.5  5.   7.5 10. ]

print(np.zeros((2, 3)))
# [[0. 0. 0.]
#  [0. 0. 0.]]

print(np.ones((2, 3)))
# [[1. 1. 1.]
#  [1. 1. 1.]]

print(np.full(5, 10))         # [10 10 10 10 10]

print(np.full((2, 3), 7))
# [[7 7 7]
#  [7 7 7]]

print(np.eye(3))
# [[1. 0. 0.]
#  [0. 1. 0.]
#  [0. 0. 1.]]
```

### 2. Array Attributes

- `ndim`: number of dimensions
- `shape`: size along each dimension
- `size`: total number of elements
- `dtype`: data type of the elements

```python
arr = np.array([[1, 2, 3], [4, 5, 6]])
print(arr.ndim)   # 2
print(arr.shape)  # (2, 3)
print(arr.size)   # 6
print(arr.dtype)  # int64
```

### 3. Statistical / Aggregation Functions

```python
arr = np.array([10, 20, 30, 40])

print(np.sum(arr))     # 100
print(np.mean(arr))    # 25.0
print(np.median(arr))  # 25.0
print(np.min(arr))     # 10
print(np.max(arr))     # 40
print(np.std(arr))     # 11.180339887498949
print(np.var(arr))     # 125.0

print(np.median([10, 30, 20, 40, 50]))  # 30.0
```

### Changing the Data Type

```python
arr = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
float_arr = arr.astype(np.float64)
print(float_arr, float_arr.dtype)
# [[1. 2. 3.]
#  [4. 5. 6.]
#  [7. 8. 9.]] float64
```

---

## Operations on NumPy Arrays

### 1. Reshaping

Converts 2×3 into 3×2.

```python
arr = np.array([[1, 2, 3], [4, 5, 6]])
reshaped = arr.reshape((3, 2))
print(reshaped, reshaped.shape)
# [[1 2]
#  [3 4]
#  [5 6]] (3, 2)
```

### 2. Flatten

Converts any multi-dimensional array into a 1D array.

```python
arr = np.array([[10, 20], [30, 40], [50, 60]])
print(arr.flatten())  # [10 20 30 40 50 60]
```

### 3. Indexing

```python
arr = np.array([[1, 2, 3], [4, 5, 6]])
print(arr[0][1])  # 2

arr = np.array([1, 2, 3, 4, 5])
print(arr[0])     # 1
```

### 4. Fancy and Boolean Indexing

```python
arr = np.array([1, 2, 3, 4, 5])
print(arr[[0, 1, 3]])     # [1 2 4]  (fancy)
print(arr[arr > 2])       # [3 4 5]  (boolean)
print(arr[arr % 2 == 0])  # [2 4]
```

### 5. Slicing `[start:end:step]`

```python
arr = np.array([1, 2, 3, 4, 5])
print(arr[1:4])  # [2 3 4]
print(arr[1:])   # [2 3 4 5]
print(arr[:4])   # [1 2 3 4]
print(arr[::2])  # [1 3 5]
```

## Slicing: Python List vs NumPy Array

- **Python list:** slicing makes a **copy**, therefore slow
- **NumPy array:** slicing makes a **view** of the original, therefore fast

```python
nums = [1, 2, 3, 4, 5]
sub_list = nums[1:3]
sub_list[0] = 200
print(sub_list)  # [200, 3]
print(nums)      # [1, 2, 3, 4, 5]  (unchanged)

arr = np.array([1, 2, 3, 4, 5])
sub_arr = arr[1:3]
sub_arr[0] = 200
print(sub_arr)   # [200   3]
print(arr)       # [  1 200   3   4   5]  (changed)
```

Use `.copy()` if you need a copy:

```python
arr = np.array([1, 2, 3, 4, 5])
sub_arr = arr[1:3].copy()
sub_arr[0] = 200
print(arr)       # [1 2 3 4 5]
```

## Common NumPy Data Types

- **Integers:** `int32`, `int64`
- **Floating point:** `float32`, `float64`
- **Boolean:** `bool`
- **Complex:** `complex64`, `complex128`
- **String:** `S` (byte string), `U` (Unicode string)
- **Object:** `object` (generic Python objects)

---

## Axes in Multi-dimensional Arrays

| Dimension | Axes | Meaning |
|---|---|---|
| 1D | 1 | axis 0 |
| 2D | 2 | axis 0: rows (vertical), axis 1: columns (horizontal) |
| 3D | 3 | axis 0: layers, axis 1: rows, axis 2: columns |

> More dimensions means more "directions" you can index along.

### Grayscale vs Colour Images

- A grayscale pixel is a value from 0 to 255, so the image is a **2D array** (rows × columns).
- A colour (RGB) image stacks three 2D grids, so it is a **3D array**.
- Layer 0 = R, layer 1 = G, layer 2 = B
- Pure red ≈ `(255, 0, 0)`, blue ≈ `(0, 0, 255)`

### Sum Along Axes

```python
arr2D = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print(np.sum(arr2D))          # 45
print(np.sum(arr2D, axis=0))  # [12 15 18]
print(np.sum(arr2D, axis=1))  # [ 6 15 24]
print(arr2D[0:2, 1:2])
# [[2]
#  [5]]
```

- `axis=0`: operates down the columns (collapses rows)
- `axis=1`: operates across the rows (collapses columns)
- Slicing syntax: `arr[row_start:row_end, col_start:col_end]`

## 3D Arrays

```python
arr3D = np.array([[[1, 2], [3, 4], [5, 6]],
                  [[7, 8], [9, 10], [11, 12]]])
print(arr3D.shape)     # (2, 3, 2)

# Indexing
print(arr3D[0, 1, 1])  # 4
print(arr3D[1, 1, 1])  # 10

# Slicing
print(arr3D[:, 0, :])  # first row of both layers
# [[1 2]
#  [7 8]]
print(arr3D[:, :, 0])  # first column of both layers
# [[ 1  3  5]
#  [ 7  9 11]]

# Replace the first row of each layer
arr3D[:, 0, :] = 99
print(arr3D)
# [[[99 99]
#   [ 3  4]
#   [ 5  6]]
#
#  [[99 99]
#   [ 9 10]
#   [11 12]]]
```

---

## Vectorization

```python
arr = np.array([1, 2, 3, 4, 5])
arr2 = np.array([6, 7, 8, 9, 10])
print(arr ** 2)    # [ 1  4  9 16 25]
print(arr + 10)    # [11 12 13 14 15]
print(arr + arr2)  # [ 7  9 11 13 15]
```

## Broadcasting

Scaling arrays without using extra memory.

`[1, 2, 3, 4, 5] + 5` behaves like `[1, 2, 3, 4, 5] + [5, 5, 5, 5, 5]`

### Rules

NumPy compares shapes starting from the rightmost dimension and moving left. Two dimensions are compatible when:

1. They are equal, or
2. One of them is 1

- `(3, 2)` and `(5, 2)`: not possible, because 3 ≠ 5
- `(3, 2)` and `(1, 2)`: possible

```python
a = np.array([1, 2, 3, 4, 5])                     # (5,)
b = np.array([[1, 2, 3, 4, 5], [1, 2, 3, 4, 5]])  # (2, 5)
print(a + b)
# [[ 2  4  6  8 10]
#  [ 2  4  6  8 10]]
```

Adding shapes `(3, 5)` and `(2, 5)` raises a `ValueError`.

## Vector Normalization

Transforming values so they fit a specific scale or range.

```python
arr = np.array([[1, 2], [3, 4]])
mean = np.mean(arr)    # 2.5
std_dev = np.std(arr)  # 1.118033988749895
print((arr - mean) / std_dev)
# [[-1.34164079 -0.4472136 ]
#  [ 0.4472136   1.34164079]]
```

### The Maths

- Mean = (1 + 2 + 3 + 4) / 4 = 2.5
- SD = √( Σ(valᵢ − mean)² / N )
- valᵢ − mean: `[[-1.5, -0.5], [0.5, 1.5]]`
- Squared: `[[2.25, 0.25], [0.25, 2.25]]`
- Sum = 5, so SD = √(5/4) ≈ 1.118

---

## More Mathematical Functions

### 1. Aggregation

- `prod()`: product of all elements
- `argmin()`: index of the smallest element
- `argmax()`: index of the largest element

```python
arr = np.array([1, 2, 3, 4, 5])
print(np.prod(arr))    # 120
print(np.argmin(arr))  # 0
print(np.argmax(arr))  # 4
```

### 2. Power Functions

```python
print(np.square(arr))    # [ 1  4  9 16 25]
print(np.sqrt(arr))      # [1.  1.41421356  1.73205081  2.  2.23606798]
print(np.power(arr, 3))  # [  1   8  27  64 125]
```

### 3. Log and Exponent Functions

```python
print(np.log(arr))    # [0.  0.69314718  1.09861229  1.38629436  1.60943791]
print(np.log10(arr))  # [0.  0.30103  0.47712125  0.60205999  0.69897]
print(np.log2(arr))   # [0.  1.  1.5849625  2.  2.32192809]
print(np.exp(arr))    # [2.71828183  7.3890561  20.08553692  54.59815003  148.4131591]
```

### 4. Rounding, Unique, Sort and Absolute

```python
print(np.round(3.14))  # 3.0  (round off)
print(np.ceil(3.14))   # 4.0  (round up)
print(np.floor(3.14))  # 3.0  (round down)
print(np.trunc(3.14))  # 3.0  (truncate)

arr = np.array([1, 2, 3, 4, 8, 5, 2, 5])
print(np.unique(arr))  # [1 2 3 4 5 8]
print(np.sort(arr))    # [1 2 2 3 4 5 5 8]
print(np.abs(arr))     # [1 2 3 4 8 5 2 5]
```