# Multiples Counter (Python)

This is a simple **Python 3** program that counts how many numbers in a given list are multiples of numbers from **1 to 9** and stores the result in a dictionary.

```python
# Program to count multiples of 1-9 in a list

# Input list of numbers
numbers = [1, 2, 8, 9, 12, 46, 76, 82, 15, 20, 30]

result = {}  # Dictionary to store counts for each number (1 to 9)

# Loop through numbers from 1 to 9
for i in range(1, 10):
    count = 0
    for num in numbers:
        if num % i == 0:  # Check if current number is a multiple of i
            count += 1
    result[i] = count  # Store the count in the dictionary

# Print final dictionary
print(result)
