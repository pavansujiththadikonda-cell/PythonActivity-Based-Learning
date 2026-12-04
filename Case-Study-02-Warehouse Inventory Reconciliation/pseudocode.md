PSEUDOCODE – WAREHOUSE INVENTORY RECONCILIATION

1. START

2. DISPLAY "Warehouse Inventory Reconciliation"

3. INPUT product_name

4. INPUT expected_stock

5. INPUT actual_stock

6. CALCULATE difference = actual_stock - expected_stock

7. DISPLAY "Inventory Report"

8. DISPLAY product_name
   DISPLAY expected_stock
   DISPLAY actual_stock

9. IF difference == 0 THEN
       DISPLAY "Status: Stock Matched"

   ELSE IF difference > 0 THEN
       DISPLAY "Status: Surplus Stock"
       DISPLAY "Extra Items:", difference

   ELSE
       DISPLAY "Status: Stock Shortage"
       DISPLAY "Missing Items:", ABS(difference)

10. DISPLAY closing separator

11. END