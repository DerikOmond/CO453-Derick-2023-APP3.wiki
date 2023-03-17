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
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt1/Standard.png)
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt1/Invalid%20num.png)
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt1/Invalid%20datatype.png)
### Option 2
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt2/Standard.png)
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt2/Weird%20name.png)
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt2/Wrong%20mark.png)
### Option 3
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt3/Output%20Marks.png)
### Option 4
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt4/Output%20stats.png)
### Option 5
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt5/Output%20grade%20profile.png)
### Option 6
![](https://github.com/DerikOmond/CO453-Derick-2023-APP3/blob/main/Images/UnitTest/Opt6/Exit.png)
## Evaluation
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limi