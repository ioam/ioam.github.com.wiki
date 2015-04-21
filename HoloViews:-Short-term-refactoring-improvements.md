
* A new utility:

```python
def get_common(obj, attribute, default, ignore_auxillary=True, disallowed=[]):
```

Takes an object, an attribute string, a default (to return if not all common), ``ignore_auxillary`` to include or exclude auxillary elements, and a ``disallowed`` list such that the default is returned if the return value is disallowed.