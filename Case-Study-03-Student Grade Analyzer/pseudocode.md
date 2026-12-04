# Student Grade Analyzer – Pseudocode

1. START

2. DISPLAY "Student Grade Analyzer"

3. INPUT student_name

4. INPUT marks for five subjects

5. CALCULATE total = mark1 + mark2 + mark3 + mark4 + mark5

6. CALCULATE average = total / 5

7. DISPLAY student_name
   DISPLAY total
   DISPLAY average

8. IF average >= 90 THEN
       grade = "A"
   ELSE IF average >= 80 THEN
       grade = "B"
   ELSE IF average >= 70 THEN
       grade = "C"
   ELSE IF average >= 60 THEN
       grade = "D"
   ELSE IF average >= 50 THEN
       grade = "E"
   ELSE
       grade = "F"

9. DISPLAY grade

10. IF average >= 50 THEN
        DISPLAY "Pass"
    ELSE
        DISPLAY "Fail"

11. DISPLAY closing separator

12. END