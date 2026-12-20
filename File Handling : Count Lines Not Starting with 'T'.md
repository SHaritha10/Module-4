# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
```
def count_lines_not_starting_with_t(filename="story.txt"):
    count = 0
    try:
        with open(filename, "r") as file:
            for line in file:
                if not line.startswith("T"):
                    count += 1
        print(f"Number of lines not starting with 'T': {count}")
    except FileNotFoundError:
        print(f"Error: The file '{filename}' was not found.")


if __name__ == "__main__":
    count_lines_not_starting_with_t("story.txt")
```

## Output
```
Number of lines not starting with 'T': 2
```
## Result
Thus, the Python program to count the number of lines in story.txt that do not start with the alphabet 'T' was successfully implemented, executed, and verified.
