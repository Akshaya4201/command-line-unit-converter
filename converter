
def km_to_miles(km):
    return km * 0.621371


def miles_to_km(miles):
    return miles / 0.621371


def kg_to_pounds(kg):
    return kg * 2.20462


def pounds_to_kg(pounds):
    return pounds / 2.20462


def celsius_to_fahrenheit(celsius):
    return (celsius * 9 / 5) + 32


def fahrenheit_to_celsius(fahrenheit):
    return (fahrenheit - 32) * 5 / 9


while True:
    print("\n===== UNIT CONVERTER =====")
    print("1. Kilometers to Miles")
    print("2. Miles to Kilometers")
    print("3. Kilograms to Pounds")
    print("4. Pounds to Kilograms")
    print("5. Celsius to Fahrenheit")
    print("6. Fahrenheit to Celsius")
    print("7. Exit")

    choice = input("Enter your choice: ").strip()

    if choice == "7":
        print("Thank you for using Unit Converter!")
        break

    if choice not in ["1", "2", "3", "4", "5", "6"]:
        print("Invalid choice! Please try again.")
        continue

    try:
        value = input("Enter value: ").strip()

        if value == "":
            print("Value cannot be empty!")
            continue

        number = float(value)

        if choice in ["1", "2", "3", "4"] and number < 0:
            print("Length and weight cannot be negative!")
            continue

    except ValueError:
        print("Please enter a valid number!")
        continue

    if choice == "1":
        result = km_to_miles(number)
        print(f"Result: {result:.2f} miles")

    elif choice == "2":
        result = miles_to_km(number)
        print(f"Result: {result:.2f} km")

    elif choice == "3":
        result = kg_to_pounds(number)
        print(f"Result: {result:.2f} pounds")

    elif choice == "4":
        result = pounds_to_kg(number)
        print(f"Result: {result:.2f} kg")

    elif choice == "5":
        result = celsius_to_fahrenheit(number)
        print(f"Result: {result:.2f} °F")

    elif choice == "6":
        result = fahrenheit_to_celsius(number)
        print(f"Result: {result:.2f} °C")
