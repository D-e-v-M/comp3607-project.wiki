**# Welcome to our COMP 3607 project wiki !!!**


## Introduction:
 
### - Team Members:
1. Avkash Gosine - 816027622
2. Devesh Motie - 816029692
3. Katia Maharaj-Phagoo - 816029857
4. Namrata Jaganath - 816030364
5. Richard Rattansingh - 816033508
6. Sanjeev Praboocharan - 816031060


### - Project scope and purpose:
The purpose of this project is to develop an automated judge system for evaluating assignments in the Object-Oriented Programming I course (COMP 2603). This will reduce the total time and energy exerted by the lecturer and other markers, who currently have to manually evaluate the large number of individual assignments submitted throughout the semester. The system will grade the assignments based on predetermined factors, such as a detailed grading scheme. The marked assignments can then be digitally reviewed and approved by the lecturer before it is recorded to the UWI database.


## Analysis: Major requirements and use cases, Target students:
* The system will read Java code, as it is the only programming language utilized in Object-Oriented Programming I.
* The system will have different user types, allowing lecturers to login for different tasks.
* The system will generate preliminary feedback to the user in terms of grade/mark.
* The system will allow lecturers to login and review the graded assignments and change the grade at his/her discretion.
* The system will allow lecturers to make comments on each assignment.
* The system will store all user login info, assignments, and grades locally.
* The system can integrate with plagiarism detection tools, such as Turnitin, to identify cases of plagiarism.
* The system will be scalable to handle a large number of assignments from a large number of students, across several years.
* The system will implement authorization tools to ensure data privacy and security.
* The system will integrate itself to the myeLearning system already used by UWI



## Design: Design patterns used, Conformance to SOLID, Class Diagram
1. Facade Design Pattern: The ProjectManager class serves as a facade, providing a simplified and unified interface to the complex process of evaluating student submissions. It encapsulates the logic for extracting secondary zip files and processing student submissions.
2. Builder Design Pattern: The Builder pattern is used to construct a complex object step by step. In this case for generating a PDF report with test results. The PDFGenerator class constructs a PDF document step by step, adding a title, test results, feedback and an overall score. This provides flexibility in creating different types of reports.
3. Strategy Design Pattern: The use of a common interface (TestInterface) and the implementation of getMarks() in different test cases resembles the Strategy Pattern. Each test case acts as a strategy, implementing its specific behavior (getMarks() method) while adhering to the common interface.
4. Composite Pattern: The TestSuite is composed of different types of tests (PassengerTest, FlightTest, LuggageSlipTest, LuggageManifestTest). The Composite Pattern allows individual objects and compositions of objects to be treated uniformly. The TestSuite treats each test as a component and invoke their methods uniformly.


## Implementation: How to run, Setup requirements
- Say some prayers
- Press run 
- Give us full marks

