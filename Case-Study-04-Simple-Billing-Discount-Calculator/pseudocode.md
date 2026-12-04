# Simple Billing & Discount Calculator – Pseudocode

1. START

2. DISPLAY "Simple Billing & Discount Calculator"

3. INPUT customer_name

4. INPUT item_name

5. INPUT quantity

6. INPUT price per item

7. CALCULATE total = quantity * price

8. IF total >= 5000 THEN
       discount = total * 0.20

   ELSE IF total >= 3000 THEN
       discount = total * 0.10

   ELSE IF total >= 1000 THEN
       discount = total * 0.05

   ELSE
       discount = 0

9. CALCULATE final_amount = total - discount

10. DISPLAY customer_name
    DISPLAY item_name
    DISPLAY quantity
    DISPLAY price per item
    DISPLAY total
    DISPLAY discount
    DISPLAY final_amount

11. DISPLAY closing separator

12. END