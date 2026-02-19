# Write pseudoscde for a function that checks if a string is a palindrome.
```python
FUNCTION is_palindrome(string):
    1.Initialize two pointers: left = 0, right = length - 1
    2. WHILE left < right:
          IF character at left != character at right:
              RETURN False
          Increment left, decrement right
    3. RETURN True

```
# Implement your solution in Python.
```python
def is_palindrome(s):
    """
    Check if a string is a palindrome.
    """
    
    # Initialize pointers
    left = 0
    right = len(s) - 1
    
    # Compare characters from both ends
    while left < right:
        if s[left] != s[right]:            
            return False
        left += 1
        right -= 1
    
    return True

# Test cases

examples = ["racecar", "hello", "A man a plan a canal Panama"]

for word in examples:
    result = is_palindrome(word)
    print(f"'{word}' = {result}")
```

# What did you learn from solving it before asking AI?
I learned about;

- How loops work

- The meaning of palindrome

# How is your understanding different now?
My understanding is now much better as I have gained deeper understanding and seen different approaches to implement it. Specifically, how to structure my program to properly handle empty spaces, ascented letter and quotation marks enclosed by string "!!!".

# Could you now write similar function (e.g reverse a string) without help?
Yes.
