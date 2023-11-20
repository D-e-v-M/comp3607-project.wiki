# Welcome to our COMP 3607 project wiki !!!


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
**1. Facade Design Pattern:** 

Description: The ProjectManager class serves as a facade, providing a simplified and unified interface to the complex process of evaluating student submissions. ProjectManager encapsulates the logic of processing student submissions by utilizing Extractor to handle extraction of secondary zip files and SubmissionProcessor to process the submissions.

SOLID Principles Conformance:
* Single Responsibility Principle (SRP): The ProjectManager class focuses on managing and coordinating the actions of the Extractor and SubmissionProcessor classes, aligning with SRP.
* Open/Closed Principle (OCP): The code doesn’t explicitly showcase extension without modification but seems open for extension by incorporating additional functionalities or classes without altering the ProjectManager itself.
* Interface Segregation Principle (ISP): The ProjectManager class appears to provide a specific and relevant interface, catering to the submission processing needs without exposing unnecessary methods or functionalities.
* Dependency Inversion Principle (DIP): The ProjectManager class depends on abstractions (interfaces) provided by Extractor and SubmissionProcessor, conforming to DIP by relying on high-level policies rather than specific implementations.

Benefits:
* Simplified Interface: Facade provides a simplified interface, hiding the complexities of the subsystems (Extractor and SubmissionProcessor in this case) and providing a single entry point (processStudentSubmissions method) for clients to interact with.
* Abstraction: It hides the complexities of the underlying systems (Extractor and SubmissionProcessor) and presents a higher-level interface, making it easier to use.

**2. Builder Design Pattern:** 

Description: The Builder pattern is used to construct a complex object step by step. In this case for generating a PDF report with test results. The PDFGenerator class constructs a PDF document step by step, adding a title, test results, feedback and an overall score. PDFGenerator is the concrete builder implementing the DocumentBuilder interface which servers as the builder.

SOLID Principles Conformance:
* Single Responsibility Principle (SRP): The PDFGenerator class has a single responsibility, i.e., constructing PDF documents based on test cases. It handles the creation of the document structure, adding test cases, formatting, and generating the PDF, adhering to the SRP.
* Open/Closed Principle (OCP): The class design is somewhat open for extension due to its separation of concerns. New functionalities or changes in the PDF generation process can be accommodated by extending this class or implementing new interfaces without modifying the existing code.
* Interface Segregation Principle (ISP): The provided class focuses on constructing PDF documents and doesn’t particularly hint at any interface that is unnecessarily fat or overloaded, adhering to ISP principles.

Benefits:
* Encapsulation: It encapsulates the construction process within the PDFGenerator class, abstracting the complexity of creating a PDF report from the client. Clients can simply invoke the necessary methods to build a PDF report without needing to understand the internal construction steps.

* Flexibility and Reusability: The pattern offers flexibility in generating various types of reports by allowing different configurations. For instance, it can be extended to include additional information or modify the layout of the PDF without modifying the client code.


**3. Strategy Design Pattern:**

Description: The use of a common interface (TestInterface) and the implementation of getMarks() and and getOverallScore() in different test cases resembles the Strategy Pattern. Each test case acts as a strategy, implementing its specific behavior (getMarks() and getOverallScore() method) while adhering to the common interface.

SOLID Principles Conformance:
* Open/Closed Principle (OCP): The use of the TestInterface with the methods getMarks() and getOverallScore() implies a strategy pattern where multiple implementations (PassengerTest, FlightTest, LuggageSlipTest, LuggageManifestTest) can provide different behaviors for calculating marks. This adheres to the OCP principle by allowing new test implementations to be added without modifying existing code.
* Interface Segregation Principle (ISP): TestInterface contains only two method getMarks() and getOverallScore(), it aligns with the ISP by keeping interfaces segregated and focused on specific behaviors. This prevents implementing unnecessary methods in classes that don’t need them.
* Dependency Inversion Principle (DIP): The MarksAwarded class depending on TestInterface instead of concrete implementations adheres to DIP, allowing high-level modules (MarksAwarded() and getOverallScore()) to depend on abstractions (TestInterface), rather than concrete classes.

Benefits:
* Flexibility: Enables swapping algorithms (test implementations) at runtime.
* Code Reusability: Encapsulates test behavior, making it reusable across different contexts.

**4. Composite Pattern:**
 
Description: The TestSuite is composed of different types of tests (PassengerTest, FlightTest, LuggageSlipTest, LuggageManifestTest). The Composite Pattern allows individual objects and compositions of objects to be treated uniformly. The TestSuite treats each test as a component and invoke their methods uniformly.

SOLID Principles Conformance:
* Single Responsibility Principle (SRP): Each test class (PassengerTest, FlightTest, LuggageSlipTest, LuggageManifestTest) has a specific responsibility related to testing a particular entity or functionality (passenger, flight, luggage slip, luggage manifest). This adheres to the SRP as each class has a single reason to change.
* Open/Closed Principle (OCP): The Composite pattern supports OCP by allowing new types of tests to be added to the TestSuite without modifying the TestSuite itself. This conforms to the principle as the TestSuite is open for extension but closed for modification.

Benefits:
* Unified Interface: Allows treating individual tests and collections of tests uniformly.
* Scalability: Adding new types of tests or combining existing tests into larger test structures can be achieved without changing the client code (TestSuite).

### - Class Diagram:
[Class Diagram - Lucidchart link](https://lucid.app/lucidchart/bfcdd5fc-006b-4be8-9467-0c0665a21907/edit?invitationId=inv_bd19da73-e2c3-4cdb-8dca-e6c55378c2c2&page=HWEp-vi-RSFO#)


## Implementation: How to run, Setup requirements:
- Place all student zipped submissions into a Submissions.zip folder.
- Add Submissions.zip to the data folder.
- Debug and run the program using the Main.java file.
- Upon completion, re add dummy files to src/main.
- PDF results of each student's assignment is found in the data folder.
