#grade_calculator.py 
student_name = input("Enter student name: ")

mark1 = float(input("Enter mark 1: "))
mark2 = float(input("Enter mark 2: "))
mark3 = float(input("Enter mark 3: "))

average = (mark1 + mark2 + mark3) / 3

print("\nStudent:", student_name)
print("Average:", round(average, 2))

if average >= 50:
    print("Result: PASS")
else:
    print("Result: FAIL")
