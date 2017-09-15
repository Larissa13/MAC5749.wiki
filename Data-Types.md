The SARPy library uses several data types to represent input data, shapes, and dataset information. They are as follows:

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

## Shape Representations
Generally, shapes in SARPy are represented by a `Shape`  object. This object is an abstraction of the many possible representations of shapes, and they are comprised of a *type descriptor* and *raw data*. A `Shape` object's bracket operator is overloaded, allowing for direct access to the raw data underneath (for example, you can access a bitmap `Shape`'s pixels using `shape_object[x,y]`, as if it were a NumPy array.

Included representations are:
* **Bitmaps** (type: `type_bitmap`): a bitmap is the basic, complete representation of a binary image. It is stored as a [NumPy 2D array](https://docs.scipy.org/doc/numpy/reference/generated/numpy.ndarray.html), where each value represents a bit and can be solved to True or False.
* **Parametric Contour** (type: `type_contour`): [group3 add details]
* **Point Set** (type: `type_point_set`): a point set is a set with the coordinates of pixels in the direct neighborhood of the object in a binary image, and it can be 4- or 8-neighborhood. It is stored as a [NumPy 2D array](https://docs.scipy.org/doc/numpy/reference/generated/numpy.ndarray.html), where the first column stored the line indexes (or x coordinates) and the second column stored the column indexes (or y coordinates) of the pixels. 
* **Landmarks** (type: `type_landmarks`): [add details]
* **Complex Contour** (type: `type_complex_contour`): [add details]
* **Polar Complex Contour** (type: `type_polar_contour`): [add details]