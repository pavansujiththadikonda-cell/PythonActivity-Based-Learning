# Electricity Bill Calculator – Pseudocode

1. START

2. DISPLAY "Electricity Bill Calculator"

3. INPUT customer_name

4. INPUT units

5. IF units <= 100 THEN
       bill = units * 2

   ELSE IF units <= 200 THEN
       bill = (100 * 2) + ((units - 100) * 3)

   ELSE IF units <= 300 THEN
       bill = (100 * 2) + (100 * 3) + ((units - 200) * 5)

   ELSE
       bill = (100 * 2) + (100 * 3) + (100 * 5)
              + ((units - 300) * 7)

6. DISPLAY "Electricity Bill"

7. DISPLAY customer_name

8. DISPLAY units

9. DISPLAY total bill

10. DISPLAY closing separator

11. END