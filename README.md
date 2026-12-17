# Online-Attendance-Management-System
import csv
import os

FILE = "attendance.csv"

def mark_attendance():
    name = input("Enter student name: ")
    roll = input("Enter roll number: ")
    status = input("Enter attendance (Present/Absent): ")

    with open(FILE, "a", newline="") as f:
        writer = csv.writer(f)
        writer.writerow([name, roll, status])

    print("Attendance marked successfully!")

def view_attendance():
    if not os.path.exists(FILE):
        print("No attendance records found.")
        return

    with open(FILE, "r") as f:
        reader = csv.reader(f)
        print("\nName | Roll Number | Status")
        for row in reader:
            print(" | ".join(row))

def main():
    while True:
        print("\n--- Attendance Management System ---")
        print("1. Mark Attendance")
        print("2. View Attendance")
        print("3. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            mark_attendance()
        elif choice == "2":
            view_attendance()
        elif choice == "3":
            print("Thank you!")
            break
        else:
            print("Invalid choice!")

main()
