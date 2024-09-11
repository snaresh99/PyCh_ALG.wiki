https://www.datacamp.com/cheat-sheet/numpy-cheat-sheet-data-analysis-in-python?utm_source=google&utm_medium=paid_search&utm_campaignid=19589720830&utm_adgroupid=152984017134&utm_device=c&utm_keyword=&utm_matchtype=&utm_network=g&utm_adpostion=&utm_creative=711801245177&utm_targetid=dsa-2219652735736&utm_loc_interest_ms=&utm_loc_physical_ms=9032154&utm_content=DSA~blog~Python&utm_campaign=230119_1-sea~dsa~tofu_2-b2c_3-us_4-prc_5-na_6-na_7-le_8-pdsh-go_9-nb-e_10-na_11-na-sep24&gad_source=1&gclid=CjwKCAjwufq2BhAmEiwAnZqw8tc3LoXgaL3HIUQrQAmbmCnDfhsx51oNCmzf-c5nSXLrmPVGP2TxrxoCm9YQAvD_BwE

* Given the fact that it's one of the fundamental packages for scientific computing, NumPy is one of the packages that you must be able to use and know if you want to do data science with Python. It offers a great alternative to python lists, as NumPy arrays are more compact, allow faster access in reading and writing items, and are more convenient and more efficient overall.

- In addition, it's partly the fundamental of other important packages that are used for data manipulation and machine learning i might already know namely:
a. Pandas
b. Scikit learn,
c. SciPy.

-> Numpy's are very often preferred over Python lists, and you'll see that selecting elements from arrays is very similar to selecting elements from lists.
* NumPy: Library is the core library for scientific computing in Python. It provides a high performance multidimensional array object, and tools for working these arrays.

>>> import numpy as np.
![image](https://github.com/user-attachments/assets/751ee7b1-e9db-4b55-9678-85f26d12691f)

>>> c = np.array([[(1.5,3,2), (4,5,6)],[(7,8,9),(11,12,13)]], dtype=float)
>>> print(c)
[[[ 1.5  3.   2. ]
  [ 4.   5.   6. ]]

 [[ 7.   8.   9. ]
  [11.  12.  13. ]]]


Two dimensional array:
>>> b = np.array([(1.5,3,2), (4,5,6)], dtype = float)
>>> print(b)
[[1.5 3.  2. ]
 [4.  5.  6. ]]

Single dimensional array:
>>> b = np.array([(1.5,3,2), (4,5,6)], dtype = float)
>>> print(b)
[[1.5 3.  2. ]
 [4.  5.  6. ]]


>>> b = np.array([(1.5,3,2), (4,5,6)], dtype = float)
>>> print(b)
[[1.5 3.  2. ]
 [4.  5.  6. ]]

>>> f = np.eye(9) # create a 2X2 identity matrix 
>>> print(f)
[[1. 0. 0. 0. 0. 0. 0. 0. 0.]
 [0. 1. 0. 0. 0. 0. 0. 0. 0.]
 [0. 0. 1. 0. 0. 0. 0. 0. 0.]
 [0. 0. 0. 1. 0. 0. 0. 0. 0.]
 [0. 0. 0. 0. 1. 0. 0. 0. 0.]
 [0. 0. 0. 0. 0. 1. 0. 0. 0.]
 [0. 0. 0. 0. 0. 0. 1. 0. 0.]
 [0. 0. 0. 0. 0. 0. 0. 1. 0.]
 [0. 0. 0. 0. 0. 0. 0. 0. 1.]]
>>> e = np.full((2,2,4),7) # Create a constant array
>>> print(e)
[[[7 7 7 7]
  [7 7 7 7]]

 [[7 7 7 7]
  [7 7 7 7]]]

>>> e = np.full((2,2),7) # Create a constant array
>>> print(e)
[[7 7]
 [7 7]]



