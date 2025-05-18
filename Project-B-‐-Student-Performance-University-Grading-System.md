# Project B – University Grading System
Project B is a simple university grading system that manages students, modules, and marks. It allows users to add students and modules, assign marks, and view detailed grade reports. The system interacts with four classes: Main, UniversitySystem, Student and Module.

**Use Case Diagram**

![image](https://github.com/user-attachments/assets/33387d85-a4cc-405e-bf67-6b4bae5c55ac)


## Use Cases and Descriptions
![image](https://github.com/user-attachments/assets/d526e0ec-c30a-429c-965a-4309b39cf54f)

**Class Diagram**

![image](https://github.com/user-attachments/assets/5047b59e-b639-4bb3-a576-72ba1da0e843)


## Class Descriptions

### **Main**
The Main class is the starting point of the application. It presents a menu-driven interface that loops until the user chooses to exit. It interacts with the University System class for all core operations.

### **UniversitySystem**
This service class manages collections of Student and Module objects. It provides methods for adding students, modules, and marks, as well as viewing student grades. It handles validation and coordinates data flow between models.

### **Student**
The Student class represents a student with an ID, name, and a map of marks for each module. It allows marks to be added or updated per module and supports retrieval of all marks for grade viewing.

### **Module**
The Module class represents a university module with a code, title, and a map of student marks. It provides methods to add marks and retrieve all associated student scores.

### **GradeCalculator**
(Utility class, assumed based on usage) Responsible for calculating grade letters and classifications based on numeric marks.

Note: For this project as I required the use of more classes, I separated some classes apart into sub-folders within my project folder titled: model, service and util. This made it easier for me to manage what I was doing by separating the classes based on their jobs.

For my diagrams, I used PlantUML.

### Video using the program:

https://youtu.be/ihF1tzWcAO8