## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
```
num = int(input("Enter a number: "))

temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print(f"{num} is a palindrome number")
else:
    print(f"{num} is not a palindrome number")
```
## Output

<img width="427" height="221" alt="{EE54CF50-C3E9-430A-A4AC-9E35602AAAE6}" src="https://github.com/user-attachments/assets/8d9fb03c-5aef-468f-ada3-0dea75c25bb7" />

<img width="453" height="195" alt="{D670CBFB-26CD-46F1-9479-BADCF19C9DB7}" src="https://github.com/user-attachments/assets/3416b5a7-b9e4-498d-bb25-a87e726441a6" />

## Result
Thus, the Python program to check whether a given number is a palindrome using loops was successfully implemented and executed, and the output was verified.
