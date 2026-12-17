# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```text = "google"
reversed_text = text[::-1]

if text == reversed_text:
	print("The string is a palindrome.")
else:
	print("The string is not a palindrome.")
```

## Output
<img width="1202" height="315" alt="743237096-cf60de3b-2f5b-43c1-b21b-32763e4d3276" src="https://github.com/user-attachments/assets/54558c26-51fd-4ed2-99bd-68165ea93922" />

## Result
The expected output is verified.
