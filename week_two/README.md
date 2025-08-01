# List Operations in Python

This program demonstrates basic list operations in Python. It performs a series of manipulations on a list, showcasing how to create, modify, and query lists using built-in methods.

## Features
- **Create an empty list**
- **Append elements**: Add multiple elements to the end of the list
- **Insert an element**: Insert a value at a specific position
- **Extend the list**: Add elements from another list
- **Remove the last element**: Remove the last item from the list
- **Sort the list**: Arrange the list in ascending order
- **Find the index of a value**: Locate the position of a specific value in the list

## Program Steps
1. **Create an empty list** called `my_list`.
2. **Append** the values `10`, `20`, `30`, and `40` to `my_list`.
3. **Insert** the value `15` at the second position (index 1).
4. **Extend** `my_list` with another list: `[50, 60, 70]`.
5. **Remove** the last element from `my_list` using `pop()`.
6. **Sort** `my_list` in ascending order using `sort()`.
7. **Find and print** the index of the value `30` in `my_list` using `index()`.

## Output
The program prints the index of the value `30` in the sorted list.

Example output:
```
Index of 30: 3
```

## How to Run
1. Make sure you have Python installed (version 3.x recommended).
2. Save the code in a file named `list.py`.
3. Open a terminal or command prompt in the directory containing `list.py`.
4. Run the program with:
   ```
   python list.py
   ```

## Notes
- The program demonstrates the use of common list methods: `append`, `insert`, `extend`, `pop`, `sort`, and `index`.
- The final list after all operations is sorted in ascending order.
- The index printed corresponds to the position of `30` in the sorted list.
