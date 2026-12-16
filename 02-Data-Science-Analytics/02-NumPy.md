# %% NumPy
# -> Designed for fast numerical computing
# -> Is the fundamental package for scientific computing with Python.
#
# Features:
# 1) Powerful N-dimensional arrays
# 2) Numerical computing tools
# 3) Open source
# 4) Interoperable
# 5) Performant - the core of NumPy is well optimized C code.
# 6) Easy to use
#
# Python list -> flexible, slow, heterogeneous
# np arrays   -> homogeneous, fast, optimised with C

# Import NumPy
import numpy as np

# NumPy Array
# The main object in NumPy is the ndarray (N-dimensional array).

# %% 1) Creating an array
arr = np.array([10, 20, 30, 40])
print(arr)                      # [10 20 30 40]

# %% 2) 2D array
arr = np.array([[1, 2, 3],
                [4, 5, 6]])
print(arr)
# [[1 2 3]
#  [4 5 6]]

arr = np.array([1, 2, 3, 4, 5])
print(arr, type(arr), arr.dtype)
# [1 2 3 4 5] <class 'numpy.ndarray'> int64

arr2 = np.array([1, 2, 3, 4, 5, "prime"])
print(arr2, type(arr2), arr2.dtype)
# ['1' '2' '3' '4' '5' 'prime'] <class 'numpy.ndarray'> <U21   (unicode str)

# %% Important array attributes & special functions
# 1) Array creation

# i) np.arange(): creates an array of numbers within a range
a = np.arange(1, 10, 2)
print(a)                        # [1 3 5 7 9]

# ii) np.linspace(): creates evenly spaced numbers between two values
a = np.linspace(0, 10, 5)
print(a)                        # [ 0.   2.5  5.   7.5 10. ]

# iii) np.zeros(): array filled with zeros
a = np.zeros((2, 3))
print(a)
# [[0. 0. 0.]
#  [0. 0. 0.]]

# iv) np.ones(): array filled with ones
a = np.ones((2, 3))
print(a)
# [[1. 1. 1.]
#  [1. 1. 1.]]

# v) np.full(): array filled with a specific value
arr = np.full(5, 10)
print(arr)                      # [10 10 10 10 10]

arr = np.full((2, 3), 7)
print(arr)
# [[7 7 7]
#  [7 7 7]]

# vi) np.eye(): identity matrix
arr = np.eye(3)
print(arr)
# [[1. 0. 0.]
#  [0. 1. 0.]
#  [0. 0. 1.]]

# %% 2) Array attributes
arr = np.array([[1, 2, 3], [4, 5, 6]])

# i) ndim: number of dimensions
print(arr.ndim)                 # 2
# ii) shape: size of the array along each dimension
print(arr.shape)                # (2, 3)
# iii) size: total number of elements
print(arr.size)                 # 6
# iv) dtype: data type of the elements
arr = np.array([1, 2, 3])
print(arr.dtype)                # int64

# %% 3) Statistical / aggregation functions
arr = np.array([10, 20, 30, 40])

# i) np.sum(): sum of all elements
print(np.sum(arr))              # 100
# ii) np.mean(): arithmetic mean (average)
print(np.mean(arr))             # 25.0
# iii) np.median(): middle value of the sorted elements
print(np.median(np.array([10, 30, 20, 40, 50])))   # 30.0
# iv) np.min(): smallest value
print(np.min(np.array([10, 30, 20, 40])))          # 10
# v) np.max(): largest value
print(np.max(np.array([10, 30, 20, 40])))          # 40
# vi) np.std(): standard deviation
print(np.std(arr))              # 11.180339887498949
# vii) np.var(): variance
print(np.var(arr))              # 125.0

# %% Properties of numpy array
arr = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
float_arr = arr.astype(np.float64)
print(float_arr, float_arr.dtype)
# [[1. 2. 3.]
#  [4. 5. 6.]
#  [7. 8. 9.]] float64

# %% Operations on NumPy arrays
# 1) Reshaping: 2x3 converts into 3x2
arr = np.array([[1, 2, 3], [4, 5, 6]])
print(arr, arr.shape)           # (2, 3)
reshaped = arr.reshape((3, 2))
print(reshaped, reshaped.shape)
# [[1 2]
#  [3 4]
#  [5 6]] (3, 2)

# 2) flatten: converts any multi-dimensional array into a 1D array
arr = np.array([[10, 20],
                [30, 40],
                [50, 60]])
flattened = arr.flatten()
print("Flattened array:", flattened)   # [10 20 30 40 50 60]

# 3) Indexing (1D & 2D array)
arr = np.array([[1, 2, 3], [4, 5, 6]])
print(arr[0][1])                # 2D -> 2   (FIXED: notes said 5; use arr[1][1] for 5)

arr = np.array([1, 2, 3, 4, 5])
print(arr[0])                   # 1D -> 1

# 4) Fancy & boolean indexing
idx = [0, 1, 3]
print(arr[idx])                 # fancy indexing -> [1 2 4]
print(arr[arr > 2])             # [3 4 5]

arr = np.array([1, 2, 3])
print(arr[arr % 2 == 0])        # [2]   (FIXED: notes said [2 4])

# 5) Slicing: [start : end : step]
arr = np.array([1, 2, 3, 4, 5])
print(arr[1:4])                 # [2 3 4]
print(arr[1:])                  # [2 3 4 5]
print(arr[:4])                  # [1 2 3 4]
print(arr[::2])                 # [1 3 5]   (FIXED: notes said [1 2 3 4 5])

# %% Slicing: Python list vs NumPy array
# Python list -> slice is a COPY (therefore slow)
# NumPy array -> slice is a VIEW, not a copy (therefore fast)

nums = [1, 2, 3, 4, 5]
sub_list = nums[1:3]
print(sub_list)                 # [2, 3]
sub_list[0] = 200
print(sub_list)                 # [200, 3]
print(nums)                     # [1, 2, 3, 4, 5]  original list unchanged

# Whereas,
arr = np.array([1, 2, 3, 4, 5])
sub_arr = arr[1:3]
print(sub_arr)                  # [2 3]
sub_arr[0] = 200
print(sub_arr)                  # [200 3]
print(arr)                      # [  1 200   3   4   5]  both changed

# If we need a copy in NumPy:
arr = np.array([1, 2, 3, 4, 5])
sub_arr = arr[1:3].copy()
print(sub_arr)                  # [2 3]
sub_arr[0] = 200
print(sub_arr)                  # [200 3]
print(arr)                      # [1 2 3 4 5]

# %% Common NumPy data types
# Integers:             int32, int64
# Floating point nums:  float32, float64
# Boolean:              bool
# Complex nums:         complex64, complex128
# String:               S (byte str) & U (unicode str)
# Object:               generic Python objects - object

# %% Axes in multi-dimensional arrays
# 1) Understanding dimensions & axes
# Dimension  # of axes  Axis meaning
# 1D         1          axis 0
# 2D         2          axis 0 -> rows (vertical direction),
#                       axis 1 -> columns (horizontal direction)
# 3D         3          axis 0 -> depth/layers,
#                       axis 1 -> rows in each layer,
#                       axis 2 -> columns
#
# Note: more dimensions = more "directions" you can move/index along.
#
# 2) Visual: grayscale vs color image
# - A single grayscale pixel is a value 0-255 -> a 2D array works fine (rows x columns).
#   (FIXED: notes said 0-256)
# - A color (RGB) image needs three 2D grids stacked together, one each for
#   the R, G, B channels -> this becomes a 3D array.
#     Layer 0 = R, Layer 1 = G, Layer 2 = B
#     A pure red pixel ~ (255, 0, 0); a blue pixel ~ (0, 0, 255)
#     So: color images -> 3D array, while B&W images -> 2D array

arr2D = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print(arr2D)
print(np.sum(arr2D))            # 45 (sum of all elements)

sum_of_columns = np.sum(arr2D, axis=0)
print(sum_of_columns)           # [12 15 18]  column-wise sum (down axis 0)

sum_of_rows = np.sum(arr2D, axis=1)
print(sum_of_rows)              # [ 6 15 24]  row-wise sum (across axis 1)

print(arr2D[0:2, 1:2])          # slicing: rows 0-1, column 1
# [[2]
#  [5]]

# Note:
# 1) axis=0 -> operate down the columns (collapses rows)
# 2) axis=1 -> operate across the rows (collapses columns)
# 3) slicing syntax: arr[row_start:row_end, col_start:col_end]

# %% 3D array
arr3D = np.array([[[1, 2], [3, 4], [5, 6]],
                  [[7, 8], [9, 10], [11, 12]]])    # 2x3x2
print(arr3D, arr3D.shape)       # (2, 3, 2)

# Layer 0 (3x2)    Layer 1 (3x2)
#   1   2            7   8
#   3   4            9  10
#   5   6           11  12

# indexing
print(arr3D[0, 1, 1])           # 4
print(arr3D[1, 1, 1])           # 10

# slicing
print(arr3D[:, 0, :])           # first row from both layers
# [[1 2]
#  [7 8]]
print(arr3D[:, :, 0])           # first column from both layers
# [[ 1  3  5]
#  [ 7  9 11]]

# array manipulation
arr3D[:, 0, :] = 99             # replacing first rows with 99
print(arr3D)
# [[[99 99]
#   [ 3  4]
#   [ 5  6]]
#  [[99 99]
#   [ 9 10]
#   [11 12]]]

# %% Vectorization & broadcasting
# vectorization
arr = np.array([1, 2, 3, 4, 5])
arr2 = np.array([6, 7, 8, 9, 10])
print(arr ** 2)                 # [ 1  4  9 16 25]
print(arr + 10)                 # [11 12 13 14 15]
print(arr + arr2)               # [ 7  9 11 13 15]

# broadcasting: scaling our arrays without using extra memory
# [1, 2, 3, 4, 5] + 5                 (vector + scalar: incompatible size)
#        converted to
# [1, 2, 3, 4, 5] + [5, 5, 5, 5, 5]   (compatible size, operation is possible)
#
# Rules for broadcasting (general):
# When operating on two arrays, NumPy compares their shapes element-wise.
# It starts with the trailing (rightmost) dimension and works its way left.
# Two dimensions are compatible when:
#   1) they're equal, or
#   2) one of them is 1
#
# (3,2) & (5,2) -> can't be broadcast (because 3 != 5)
# (3,2) & (1,2) -> broadcasting possible

arr = np.array([1, 2, 3, 4, 5])
arr2 = np.array([[1, 2, 3, 4, 5], [1, 2, 3, 4, 5]])
print(arr.shape)                # (5,)   -> 1x5
print(arr2.shape)               # (2, 5) -> 2x5
print(arr + arr2)               # (1,5) & (2,5) are compatible
# [[ 2  4  6  8 10]
#  [ 2  4  6  8 10]]

# If shapes don't match:
arr = np.array([[1, 2, 3, 4, 5], [1, 2, 3, 4, 5], [1, 2, 3, 4, 5]])
arr2 = np.array([[1, 2, 3, 4, 5], [1, 2, 3, 4, 5]])
# print(arr + arr2)   # ValueError: operands could not be broadcast together
#                     # with shapes (3,5) (2,5)

# %% Vector normalization
# Normalizing an array means transforming its values so that they fit
# into a specific scale or range.
arr = np.array([[1, 2], [3, 4]])
print(np.mean(arr))             # 2.5
print(np.std(arr))              # 1.118033988749895  (standard deviation)

mean = np.mean(arr)
std_dev = np.std(arr)
normalized_arr = (arr - mean) / std_dev
print(normalized_arr)
# [[-1.34164079 -0.4472136 ]
#  [ 0.4472136   1.34164079]]

# Mathematically, for [[1, 2], [3, 4]]:
#   mean = (1+2+3+4)/4 = 10/4 = 2.5
#   SD = sqrt( sum((val_i - mean)^2) / N )
#   val_i - mean -> [[-1.5, -0.5], [0.5, 1.5]]
#   square       -> [[2.25, 0.25], [0.25, 2.25]]
#   summation    -> 5
#   sqrt(5/4) = sqrt(1.25) ~ 1.118

# %% Some more mathematical functions
# 1) Aggregation functions
arr = np.array([1, 2, 3, 4, 5])

# i) prod(): product of all elements
print(np.prod(arr))             # 120
# ii) argmin(): index of the minimum (smallest) value
print(np.argmin(arr))           # 0
# iii) argmax(): index of the largest element
print(np.argmax(arr))           # 4

# 2) Power functions
# i) square(): square of the values
print(np.square(arr))           # [ 1  4  9 16 25]
# ii) sqrt(): square root of the values
print(np.sqrt(arr))             # [1.  1.41421356  1.73205081  2.  2.23606798]
# iii) power(arr, 3): returns arr^3  (notes use np.pow, which needs NumPy 2.0+)
print(np.power(arr, 3))         # [  1   8  27  64 125]

# %% 3) Log & exponent functions
print(np.log(arr))              # [0.  0.69314718  1.09861229  1.38629436  1.60943791]
print(np.log10(arr))            # [0.  0.30103  0.47712125  0.60205999  0.69897]
print(np.log2(arr))             # [0.  1.  1.5849625  2.  2.32192809]
print(np.exp(arr))              # [2.71828183  7.3890561  20.08553692  54.59815003  148.4131591]
                                # (FIXED: notes had an extra 1. at the start)

# %% 4) Rounding functions
print(np.round(3.14))           # 3.0  round off
print(np.ceil(3.14))            # 4.0  round up
print(np.floor(3.14))           # 3.0  round down
print(np.trunc(3.14))           # 3.0  truncate

arr = np.array([1, 2, 3, 4, 8, 5, 2, 5])
print(np.unique(arr))           # [1 2 3 4 5 8]      unique elements only
print(np.sort(arr))             # [1 2 2 3 4 5 5 8]  sorting
print(np.abs(arr))              # [1 2 3 4 8 5 2 5]  absolute (does not sort; FIXED)