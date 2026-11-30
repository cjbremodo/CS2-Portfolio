Here are the complete Python solutions for both problems, following the given program requirements and expected outputs.

## **Problem 1: Science Club Supply Organizer**

```
print("Science Club Supply Organizer")supplies = ["Glue", "Scissors", "Paper"]print("Original Supplies:")print(supplies)supplies.append("Tape")print("After Adding Tape:")print(supplies)supplies.insert(1, "Markers")print("After Inserting Markers:")print(supplies)supplies.remove("Glue")print("After Removing Glue:")print(supplies)print("Total Supplies:", len(supplies))
```

## **Problem 2: Classroom Attendance Counter**

```
print("Classroom Attendance Counter")attendance = [    "Present", "Absent", "Present",    "Present", "Absent", "Present"]for i in range(len(attendance)):    print("Student", i + 1, ":", attendance[i])present = attendance.count("Present")absent = attendance.count("Absent")total = len(attendance)print("\nAttendance Summary")print("Total Students:", total)print("Present:", present)print("Absent:", absent)
```
