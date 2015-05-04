# API reference

## Functions

### isEmptyArray(object:Object)

Checks if the provided object is an empty array.

#### Example
```javascript
utilities.isEmptyArray([]); // true
utilities.isEmptyArray([1,3,4]); // false
utilities.isEmptyArray({foo: 'bar'}); // false
```

### isNotEmptyArray(object:Object)

Checks if the provided object is not an empty array.

#### Example
```javascript
utilities.isNotEmptyArray([]); // false
utilities.isNotEmptyArray([1,3,4]); // true
utilities.isNotEmptyArray({foo: 'bar'}); // false
```