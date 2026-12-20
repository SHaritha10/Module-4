## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
def merge(dict1, dict2):
    return {**dict1, **dict2}


if __name__ == "__main__":
    dict1 = {"a": 1, "b": 2}
    dict2 = {"b": 3, "c": 4}

    merged_dict = merge(dict1, dict2)
    print("First dictionary:", dict1)
    print("Second dictionary:", dict2)
    print("Merged dictionary:", merged_dict)
```

## Output
```
First dictionary: {'a': 1, 'b': 2}
Second dictionary: {'b': 3, 'c': 4}
Merged dictionary: {'a': 1, 'b': 3, 'c': 4}
```
## Result
Thus, the Python program to merge two dictionaries and combine their key-value pairs using the merge() function and the ** unpacking operator was successfully implemented, executed, and verified.
