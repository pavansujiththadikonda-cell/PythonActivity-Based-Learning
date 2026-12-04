START

Create a list of 5 questions
Create a nested list containing 4 options for each question
Create a list of correct answers

Set score = 0

FOR each question index from 0 to length of questions - 1

    Display question number and question

    FOR each option in the current question's options
        Display option
    END FOR

    Input user answer

    IF user answer matches the correct answer THEN
        Display "Correct!"
        Increase score by 1
    ELSE
        Display "Incorrect!"
    END IF

END FOR

Display total number of questions
Display correct answers
Calculate and display wrong answers
Display final score

IF score == 5 THEN
    Display "Grade: Excellent!"
ELSE IF score >= 3 THEN
    Display "Grade: Good!"
ELSE
    Display "Grade: Keep Practicing!"
END IF

Display separator

STOP