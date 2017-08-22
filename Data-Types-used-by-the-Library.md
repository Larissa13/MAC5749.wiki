The [libname] library uses several data types to represent input data, shapes, and dataset information. They are as follows:

## Dataset types
These data types are used to represent read data sets - generally, a set of images and classes.
* *bitmap*: a bitmap is the basic, complete representation of a binary image. It is stored as a [NumPy 2D array](https://docs.scipy.org/doc/numpy/reference/generated/numpy.ndarray.html), where each value represents a bit and can be solved to True or False.
* *target*: a target, or class, is a single element's class in a supervised setting. This may be a text label, or, more commonly, an integer.

A dataset, such as those loaded using the functions in the [datasets](sarpy/datasets) module, will often be composed of two vectors: a _bitmaps_ vector and a _targets_ vector. Each function in [datasets](sarpy/datasets) returns a dictionary with those two vectors. Example:
```python
>>> from sarpy.datasets import load_mpeg7
>>> dataset = load_mpeg7()
>>> len(dataset['bitmaps']), len(dataset['targets'])
(1400, 1400)
>>> type(dataset['bitmaps'][0]), type(dataset['targets'][0])
(<class 'numpy.ndarray'>, <class 'numpy.uint8'>)
```