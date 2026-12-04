START

Create an empty list called expenses
Create an empty list called categories

REPEAT
    Display menu:
        1. Add Expense
        2. View Expenses
        3. Calculate Total
        4. Exit

    Input choice

    IF choice is 1 THEN
        Input expense category
        Input expense amount

        IF amount > 0 THEN
            Add category to categories list
            Add amount to expenses list
            Display "Expense added successfully!"
        ELSE
            Display "Enter a valid expense amount."
        END IF

    ELSE IF choice is 2 THEN
        IF expenses list is empty THEN
            Display "No expenses recorded."
        ELSE
            Display "Expense List"
            FOR each index from 0 to length of expenses - 1
                Display category and corresponding expense
            END FOR
        END IF

    ELSE IF choice is 3 THEN
        Calculate total = sum of expenses
        Display total expenses

    ELSE IF choice is 4 THEN
        Display "Thank you for using the Expense Tracker!"
        EXIT LOOP

    ELSE
        Display "Invalid choice. Please try again."
    END IF

UNTIL user chooses Exit

Display separator

STOP