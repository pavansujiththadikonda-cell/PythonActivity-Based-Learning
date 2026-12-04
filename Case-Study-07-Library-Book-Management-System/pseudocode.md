START

Create an empty list called books

REPEAT
    Display menu:
        1. Add Book
        2. View Books
        3. Search Book
        4. Exit

    Input choice

    IF choice is 1 THEN
        Input book name
        Add book name to books list
        Display "Book added successfully!"

    ELSE IF choice is 2 THEN
        IF books list is empty THEN
            Display "No books available."
        ELSE
            Display "Available Books:"
            FOR each book in books
                Display book
            END FOR
        END IF

    ELSE IF choice is 3 THEN
        Input book name to search
        IF book name exists in books list THEN
            Display "Book found!"
        ELSE
            Display "Book not found."
        END IF

    ELSE IF choice is 4 THEN
        Display "Thank you for using the Library System!"
        EXIT LOOP

    ELSE
        Display "Invalid choice. Please try again."
    END IF

UNTIL user chooses Exit

Display separator

STOP