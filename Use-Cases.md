This page includes 12 use cases and a few alternate flows. The use cases pass if all of their conditions are met. It fails otherwise.

## Use Case 01: Predefined Users  
**Basic Flow:**
1.  Force quit the application
2.  Login as testuser1
3.  Display the username 'testuser1'
4.  Logout
5.  Login as admin2
6.  Display the username 'admin2'
7.  Display something specific to the admin user.
    1.  Something like an admin button or a link to edit items.

## Use Case 02: Persistence  
**Basic Flow:**
1.  Add an item to the database
2.  Force quit the application
3.  Show the item added in step 1 is still in the database
4.  Change an item in the database
5.  Force quit the application
6.  Show the item modifications from step 4 have been saved

## Use Case 03: Add a user  
**Basic Flow:**
1.  Login as an Admin user.
2.  Navigate to the Admin menu.
3.  Click the “Add User” button.
4.  Fill in the username, password, user role.
    1.  User chooses between either instructor or admin for the user role.
5.  Click the “Confirm” button.
6.  The new user is added to the user table.

**Alternate Flow:**
1.  Handling username taken: In step 5, the user entered a username that already exists.
    1.  A message appears saying the username is taken.
    2.  User enters a different username.
    3.  User clicks the “Confirm” button again to check if the username is available.
        1.  If the username is available the new user is added to the user table.
        2.  If the username is not available, the user repeats these steps until a unique username is entered.

## Use Case 04: Delete a user  
**Basic Flow:**
1.  Login as an Admin user.
2.  Navigate to the Admin menu.
3.  Click the “Remove User” button.
4.  A list of users is displayed with a checkbox next to each listing.
5.  Click the checkbox corresponding to the user to be removed.
6.  Click the “Remove” button.
7.  The user is removed from the user table.

**Alternate Flow:**
1.  Handling removal of instructor user with in-session course: In step 6, the Admin user selected an instructor user that is currently leading a course with unfinalized grades.
    1.  A popup window appears with a message prompting the Admin user to select a different instructor to lead the courses for the instructor user being removed.
    2.  A list of courses led by the instructor being removed appears in the popup window alongside a dropdown of instructors for each course.
    3.  Select the new instructor for each course in the dropdown menus.
    4.  Click the “Confirm” button.
    5.  The target user is removed from the user table and the lead instructor for the courses are modified in the course table.

## Use Case 05: Add a course  
**Basic Flow:**
1.  Login as an Admin user.
2.  Navigate to the Admin menu.
3.  Click the “Add Course” button.
4.  Fill out the course name, semester, course instructor.
5.  Click the “Confirm” button.
6.  The new course is added to the course table.

## Use Case 06: Remove a course  
**Basic Flow:**
1.  Login as an Admin user.
2.  Navigate to the Admin menu.
3.  Click the “Remove Course” button.
4.  A list of courses eligible for removal is displayed with a checkbox next to each course.
    1.  For a course to be eligible for removal, it must not be active nor have any graded assignments.
5.  Click the checkbox corresponding to the course to be removed.
6.  Click the “Remove” button.
7.  The course is removed from the course table.

## Use Case 07: Enroll students  
**Basic Flow:**
1.  Login as an Admin user.
2.  Click the “Enroll Students” button.
3.  A list of active and upcoming courses is displayed.
4.  Click the course for which the student is to be enrolled in.
5.  Enter the student’s ID number.
6.  Click the “Submit” button.
7.  The student is added to the enrollment table for the course.

**Alternate Flow:**
1.  Handling adding more than one student at once: After step 5, the instructor wishes to enroll additional students to the course.
    1.  Click the floating “+” button.
    2.  Enter the next student’s ID number.
    3.  Repeat the previous 2 steps for the remaining student IDs.
    4.  Once all student IDs have been entered click the “Submit” button.
    5.  The list of students is added to the enrollment table for the course.

## Use Case 08: Add an assignment  
**Basic Flow:**
1.  Login as an Instructor user.
2.  Click the “Add Assignment” button.
3.  Fill out the assignment name, course, points, and due date fields.
4.  Click the “Confirm” button.
5.  The new assignment is added to the assignment table.

**Alternate Flow:**
1.  Handling invalid assignment input: In step 4, the instructor user entered assignment information that is not valid.
    1.  A message indicating which fields are invalid appears informing the user that the information entered for the corresponding field is not valid.
        1.  The assignment name must be unique for that course.
        2.  The due date must be within the course’s time span.
    2.  The user enters new information into the invalid fields.
    3.  The user clicks the “Confirm” button.
        1.  If the new information entered is valid, the new assignment is added to the assignment table.
        2.  If the new information entered is invalid, these steps are repeated until all fields are valid.

## Use Case 09: Remove an assignment  
**Basic Flow:**
1.  Login as an Instructor user.
2.  Click the “Remove Assignment” button.
3.  A list of buttons for each course led by the instructor is displayed.
4.  Click the button corresponding to the course for which the assignment is to be removed.
5.  A list of assignments eligible for removal for the course is displayed along with a checkbox for each assignment.
    1.  To be eligible for removal, the assignment must not contain any grades.
6.  Select the checkbox corresponding to the assignment to be removed.
7.  Select the “Remove” button.
8.  The assignment is removed from the assignment table.

## Use Case 10: Modify an assignment  
**Basic Flow:**
1.  Login as an Instructor user.
2.  Click the “Modify Assignment” button.
3.  A list of buttons for each course led by the instructor is displayed.
4.  Click the button corresponding to the course for which the assignment is to be modified.
5.  A list of assignments for the course is displayed along with a “Modify” button for each assignment.
6.  Select the “Modify” button corresponding to the assignment to be modified.
7.  A window pops up with the course information.
8.  Update the target values for the assignment.
9.  Click the “Confirm” button when finished updating the target values.
10. The assignment is updated in the assignment table.

**Alternate Flow:**
1.  Handling invalid assignment input: In step 8, the instructor user entered assignment information that is not valid.
    1.  A message indicating which fields are invalid appears informing the user that the information entered for the corresponding field is not valid.
        1.  The assignment name must be unique for that course.
        2.  The due date must be within the course’s time span.
    2.  The user enters new information into the invalid fields.
    3.  The user clicks the “Confirm” button.
        1.  If the new information entered is valid, the assignment information is updated in the assignment table.
        2.  If the new information entered is invalid, these steps are repeated until all fields are valid.

## Use Case 11: Grade an assignment  
**Basic Flow:**
1.  Login as an Instructor user.
2.  Click the “Grade Assignments” button.
3.  A list of buttons for each course led by the instructor is displayed.
4.  Click the button corresponding to the course for which assignments are to be graded.
5.  A list of assignments for the course is displayed along with a “Grade” button for each assignment.
6.  Select the “Grade” button corresponding to the assignment to be graded.
7.  A list of students and their grades are displayed.
8.  Update the grades of the target students for the assignment.
9.  Click the “Confirm” button when finished updating the grades.
10. The grades for that assignment are updated in the grade table.

## Use Case 12: Finalize grades  
**Basic Flow:**
1.  Login as an Instructor user.
2.  Click the “Finalize Grades” button.
3.  A list of courses led by the instructor is displayed with a checkbox next to each course as well as the number of ungraded assignments.
4.  Select the corresponding checkbox for the course for which the grades are to be finalized.
5.  Click the “Finalize” button.
6.  The grades for that course are finalized and are updated in the grade table.

**Alternate Flow:**
1.  Handling finalizing grades for a course with ungraded assignments: In step 4, the instructor selected a course which has ungraded assignments.
    1.  A message appears informing the instructor that there are assignments that still need to be graded for the selected course.
    2.  The instructor goes back and follows the steps for “Grade assignment”.
    3.  After all the assignments have been graded for the course, go back to the landing page and resume at step 2.