# Simple-calculator
Basic Calculator
from IPython.core.display import display_svg
import tkinter as tk
from tkinter import messagebox
import random
import datetime
def add (x,y): return x + y
"""return the sum of x and y"""
def subtract(x, y):
    """Return the difference of x and y."""
    return x - y

def multiply(x, y):
    """Return the product of x and y."""
    return x * y
def divide(x, y):
    """Return the division of x by y, handling division by zero."""
    if y == 0:
        raise ZeroDivisionError("Division by zero is not allowed.")
    return x / y
def get_number(prompt):
  """safely get a float number from user input"""
  while True:
    try:
      return float(input(prompt))
    except ValueError:
      print("Invalid input. Please enter a number.")

def main():
    print("===Python Calculator===")
    print("Addition")
    print("subtraction")
    print('Division')
    print("Mulitplication") 
    while True: 
        choice = input("Enter your choice (1/2/3/4): ") 
        if choice in ('1', '2', '3', '4'): 
            num1 = get_number("Enter first number:")
            num2 = get_number("Enter second number:")

            try:
                if choice == '1':
                    result = add(num1, num2)
                    op = "+"
                elif choice == '2':
                    result = subtract(num1, num2)
                    op = "-"
                elif choice == '3':
                    result = multiply(num1, num2)
                    op = "*"
                elif choice == '4':
                    result = divide(num1, num2)
                    op = "/"

                print(f"{num1} {op} {num2} = {result}")

            except ZeroDivisionError as e:
                print(f"Error: {e}")

        else:
            print("Invalid choice. Please select 1, 2, 3, or 4.")
        again = input("Do you want to perform another calculation? (y/n): ").strip().lower()
        if again != 'y':
            print("Goodbye!")
            break

if __name__ == "__main__":
  main()
