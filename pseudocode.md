
# Pseudocode – Attendance Recovery Computation

1. START

2. DISPLAY "ATTENDANCE RECOVERY SYSTEM"

3. INPUT total_classes
4. INPUT attended_classes
5. INPUT required_percentage

6. IF total_classes <= 0 OR attended_classes < 0 OR attended_classes > total_classes OR required_percentage <= 0 OR required_percentage > 100 THEN
      DISPLAY "Invalid input! Please enter valid values."

   ELSE

      current_percentage = (attended_classes / total_classes) * 100

      DISPLAY current_percentage

      IF current_percentage >= required_percentage THEN
          DISPLAY "Status: Eligible"
          DISPLAY "You have already reached the required attendance."

      ELSE
          DISPLAY "Status: Not Eligible"

          additional_classes = 0

          WHILE ((attended_classes + additional_classes) /
                 (total_classes + additional_classes)) * 100 < required_percentage

              additional_classes = additional_classes + 1

          END WHILE

          DISPLAY "Minimum consecutive classes to attend:", additional_classes

          DISPLAY "Total classes after recovery:",
                  total_classes + additional_classes

      END IF

   END IF

7. DISPLAY "Thank you!"

8. STOP
