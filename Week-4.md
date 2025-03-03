1. Building on Week 3, create a Module class with attributes (module) name, (module) code. The
module name and code should be passed into the constructor.

![image](https://github.com/user-attachments/assets/81b38677-2fcb-4617-a0b2-11c47883538f)

2. In your Course class (from the previous week), add an attribute that is an instance of the ArrayList
class. Then in your Course constructor, add four module objects (with module names and codes) to
the module ArrayList.

![image](https://github.com/user-attachments/assets/3f52df62-d051-4902-9559-a35008156d2b)

3. Now modify the print method of the Course class to output the details of the four modules that are
stored in the arraylist.

![image](https://github.com/user-attachments/assets/41b62b04-d86c-491b-aab8-5b8ea6d273d4)


4. Add an attribute to the Student class, which is an integer array (not ArrayList). This array should be
created to store four integer marks (with values between 0-100).

![image](https://github.com/user-attachments/assets/9bd30f27-a558-47e5-934e-11c8b97b1efd)


5. In the constructor of the Student class, assign a mark that will correspond with each module.

![image](https://github.com/user-attachments/assets/31972384-f7e7-4724-9122-fee12129a0de)


6. Now amend the print method to print out the module details from the ArrayList, and also print out
the mark from the marks array.

![image](https://github.com/user-attachments/assets/38819b58-cdbc-4b14-a34b-7cc2f8af6ce8)

7. Now write a random number generator that will return a number between 0 and 100. Use this to
assign a mark to each of the modules.

![image](https://github.com/user-attachments/assets/790480a7-57bb-47e0-bdbf-4fe8afbe53f2)
![image](https://github.com/user-attachments/assets/f6a56d91-9ce7-4f10-8331-3ba99af9d56b)

8. Now write a method in the Module class that will convert a mark to a letter grade. Utilise an
appropriate selection code to return the grade that corresponds to the integer mark that is passed
in. Output this grade inline with the mark in the print method and check that the correct grade is
printed.

![image](https://github.com/user-attachments/assets/fe6757a8-20e5-4c15-a82c-c940c34d4225)
![image](https://github.com/user-attachments/assets/d5ffd878-bc5f-4257-a619-48eac818a738)


9. Now rewrite this to use an enumerate type for Grade.

![image](https://github.com/user-attachments/assets/05faa640-6cf9-4095-a9cf-455f38fae48c)
![image](https://github.com/user-attachments/assets/2638b4ec-c9c8-4824-9c9c-142508778aa8)


10.Extension: Write a ModuleMark class to enable marks to be separated from students and modules.
Create a list of students, and then generate marks randomly for each student's four modules.
11.Extension: Furthermore, calculate descriptive statistics such as the minimum mark, the maximum
mark, and the mean mark and print them to screen. Output the student name and the mark for
each of these categories (min, max, mean).

![image](https://github.com/user-attachments/assets/8bc44a09-1703-4993-b9b1-ff9148083eac)
