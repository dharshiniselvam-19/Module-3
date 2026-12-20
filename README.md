## Name: Dharshini S
## ref no: 26010031
## 1. List Operations in Python: Sum of List Items
## 🎯 Aim
To write a Python program that calculates the sum of all elements in a list.

## 🧠 Algorithm
Define a list of numbers.
Use Python’s built-in sum() function to calculate the total.
Print the result.
## 🧾 Program
```
l=[1,2,3,4,5,6,7,8,9]
print(sum(l))
```
## Output
<img width="273" height="92" alt="image" src="https://github.com/user-attachments/assets/466f2b64-587e-4c8b-b558-9236bfde7c76" />

## Result
Successfully wrote a Python program that calculates the sum of all elements in a list.

## 2. Regex in Python: Filter Words Without the Letter 'e'
## 🎯 Aim
To write a Python program that filters out and returns all elements from a list that do not contain the letter 'e', using regular expressions (regex).

## 🧠 Algorithm
Import the re module.
Initialize an empty list l1 to store results.
Define a list of words:
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
Iterate through each word in the list:
Use re.search(r"e", i) to check if the word contains 'e'.
If not, append the word to l1.
Print the final filtered list.
## 🧾 Program
```
import re
l=[]
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
for i in items:
    if not re.search(r'e',i):
        l.append(i)
print(l)
```
## Output
<img width="513" height="202" alt="image" src="https://github.com/user-attachments/assets/c1b99768-c28d-4de1-9e82-575380023720" />

## Result
Successfully wrote a Python program that filters out and returns all elements from a list that do not contain the letter 'e', using regular expressions (regex).

## 3. Strings-Remove Nth Index Character from a String
## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
Define a function named remove that takes the input string as an argument.
Read the index n from the user input.
Initialize an empty string a to store the new string.
Iterate over each index of the string using a for loop.
Check if the current index i is not equal to n.
If i != n, append the character at index i to string a.
After the loop, return the modified string a.
Print the final result.
## 💻 Program

```
string=input()
n=int(input())
es=''
for i in range(len(string)):
    if i!=n:
        es+=string[i]
print(es)
```
## Output
<img width="311" height="238" alt="image" src="https://github.com/user-attachments/assets/2179f905-0311-4358-a9ea-f5fab46c10ca" />

## Result
Successfully wrote a Python program that accepts a string and removes the character at a specified index.

## 4. Strings-Palindrome Check in Python (Without Built-in Functions)
## 🎯 Aim
To write a Python program to check whether the string "google" is a palindrome or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
Assign the string "google" to a variable.
Reverse the string manually using slicing ([::-1]).
Compare the original string with the reversed string.
If they are equal, print that the string is a palindrome.
Otherwise, print that it is not a palindrome.
Execute the program.
## 🧾 Program
string="google"
print("the string is a palindrome." if string==string[::-1] else " it is not a palindrome")
## Output
<img width="906" height="92" alt="image" src="https://github.com/user-attachments/assets/8d41e8af-ee05-444d-838a-29c6467f297b" />

## Result
Successfully wrote a Python program to check whether the string "google" is a palindrome or not, without using built-in palindrome checking functions.

## 5. Tuple in Python: Check Element Existence
## 🎯 Aim
To write a Python program that checks if the element 'n' and the element 8 exist within a given tuple.

## 🧠 Algorithm
Define a tuple x with some letters and numbers.
Use the in operator to check if the string 'n' exists within the tuple.
Use the in operator to check if the integer 8 exists within the tuple.
Print the results.
##🧾 Program
```
tuple_=eval(input())
print('n' in tuple_)
print('8' in tuple_)
```
## Output
<img width="393" height="122" alt="image" src="https://github.com/user-attachments/assets/e65c6172-6fe9-4b0d-b4aa-0a4cdbd096cb" />

## Result
Successfully wrote a Python program that checks if the element 'n' and the element 8 exist within a given tuple.
