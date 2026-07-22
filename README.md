# Program to check if a number is in the range 1 to 100
number = int(input("Enter a number: "))

if 1 <= number <= 100:
    print(f"{number} is within the range 1 to 100.")
else:
    print(f"{number} is outside the range 1 to 100.")
2️⃣ Tax Calculation Program
python
# Tax Calculation Program
salary = int(input("Enter your salary: "))

tax = 0

if salary <= 250000:
    tax = 0
elif salary <= 500000:
    tax = (salary - 250000) * 0.05
elif salary <= 1000000:
    tax = (250000 * 0.05) + (salary - 500000) * 0.07
else:
    tax = (250000 * 0.05) + (500000 * 0.07) + (salary - 1000000) * 0.10

print("Calculated Tax:", tax)
