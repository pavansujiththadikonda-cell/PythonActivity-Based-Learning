# ATM Transaction Simulator – Pseudocode

1. START

2. DISPLAY "ATM Transaction Simulator"

3. SET balance = 10000

4. REPEAT

      DISPLAY "1. Check Balance"
      DISPLAY "2. Deposit Money"
      DISPLAY "3. Withdraw Money"
      DISPLAY "4. Exit"

      INPUT choice

      IF choice == 1 THEN
          DISPLAY current balance

      ELSE IF choice == 2 THEN
          INPUT deposit amount

          IF amount > 0 THEN
              balance = balance + amount
              DISPLAY "Deposit successful"
              DISPLAY updated balance
          ELSE
              DISPLAY "Invalid deposit amount"
          END IF

      ELSE IF choice == 3 THEN
          INPUT withdrawal amount

          IF amount > 0 AND amount <= balance THEN
              balance = balance - amount
              DISPLAY "Withdrawal successful"
              DISPLAY updated balance

          ELSE IF amount <= 0 THEN
              DISPLAY "Invalid withdrawal amount"

          ELSE
              DISPLAY "Insufficient balance"
          END IF

      ELSE IF choice == 4 THEN
          DISPLAY "Thank you for using the ATM"
          EXIT LOOP

      ELSE
          DISPLAY "Invalid choice"
      END IF

   UNTIL choice == 4

5. DISPLAY closing separator

6. END