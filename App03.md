# App03: Student Marks
### Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Basic Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
### Advanced Features
4. Calculate and display the mean mark, the minimum mark and the maximum mark
5. Calculate and display a grade profile (the percentage of students obtaining each grade)     
### Outstanding Features
6. A Mobile phone version of the App which can save, open and edit the student and their marks
7. Add code to display the student grades as a pie chart.

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
### Application features
1. Update Marks
2. Add Student
3. Output Marks
4. Output Stats
5. Output Grade Profile
6. Exit
## Design
### Flow Diagram
![Flow chart](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/Flowchart.png)
### Class Diagram 
![Class Diagram](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UML.png)
## Testing
### Original students
Student data already exists in the table.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/Output%20Marks.png)
The mean, lowest, and highest marks are calculated using the table data.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/Output%20Stats.png)
The percentages of grades achieved are also calculated using the table data.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/Output%20Grade%20Profile.png)
### Additional students
Using the second option, 5 randomised extra students with randomised marks have been added.
In the first case where they are simply printed onto the console, they have been added alongside their own index value, grade, and classification.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt3/Output%20and%20extra%20students.png)

In this case, as a result of adding grades lower than the original mean, the mean value has adjusted accordingly. Another change is also seen in the lowest mark value. Previously held by Léonce Isaev at 13 marks, the new student added, Bridget Numitor, with a mark of 10 has been found by the program to be the new lowest mark.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt4/Output%20with%20extra%20students.png)

Because more data has been added to the table, the ratio of grades awarded to each student has changed.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt5/Output%20after%20extra%20students.png)
### Results of Unit Testing
### Option 1
This is the expected way of inputting prompted values in the console. The third indexed student has their marks changed from 43 to 65. As a result, their grade also goes up from D to a B and their classification increases from a Third class to an Upper Second Class.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt1/Standard.png)
If an index that doesn't exist in the list is chosen, the user is given an invalid input message and brought back to the main menu.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt1/Invalid%20num.png)
If text is used instead of integer values, the program cannot convert the input into an integer. This stops it from being able to continue.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt1/Invalid%20datatype.png)
### Option 2
The user is expected to simply input a first and second name as well as an integer value between 0 and 100 for the mark.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt2/Standard.png)
Any characters used for the names will be accepted as a string. Therefore, names do not filter any input.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt2/Weird%20name.png)
Using anything other than numbers for the mark doesn't allow the input to be converted into an integer. As a result, the console closes.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt2/Wrong%20mark.png)
### Option 3
The third option will simply display all the students in the list alongside their details.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt3/Output%20Marks.png)
### Option 4
Displays the mean, lowest and highest marks in the current list of students. It updates when any marks are changed or students are added.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt4/Output%20stats.png)
### Option 5
Displays the percentage of the whole list of students who achieved each grade.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt5/Output%20grade%20profile.png)
### Option 6
Exits from the program.
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt6/Exit.png)
## Evaluation
1. Improvement - Option to retry if a datatype input by the user doesn't match the expected datatype or cannot be converted to the necessary datatype for the program.
2. Extension - Use google charts to represent the grade profiles in a more appealing way.
3. limitation - Inability to remove students from the list.
4. Extension - Web app version instead of solely using the console.
5. Improvement - Multiple lists of students for different classes or groups.