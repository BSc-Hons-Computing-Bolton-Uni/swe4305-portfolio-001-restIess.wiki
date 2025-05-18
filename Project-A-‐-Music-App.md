# Project A – Music Streaming App
Project A is a simple music streaming application that manages a small music library. It allows users to add, view, and remove songs, as well as filter them by play count. The system interacts with two classes: MusicApp and Song.

## Use Cases

**Use Case Diagram**

![image](https://github.com/user-attachments/assets/edf7cf38-26e1-42f7-b1c4-4a085a7f0445)

**Use Cases and Descriptions**

![image](https://github.com/user-attachments/assets/be80bee9-71a3-4f02-9b2f-f25c4a2b0faa)

## Classes

**Class Diagram**

![image](https://github.com/user-attachments/assets/6734a90e-be3f-4a2f-a629-cd0349ec836c)

**Class Descriptions**

### MusicApp
The MusicApp class acts as the entry point for the application. It maintains the music library (a list of Song objects), handles user input via the console, and provides functionality to add, remove, and display songs. It also includes logic for filtering songs based on play count.

### Song
The song class models a song with attributes: title, artist, and play count. Once created, the title and artist remain fixed, while the play count can be accessed and displayed. The class also overrides toString() for clean, formatted output.

I created my diagrams using PlantUML.

### Video using the program:
https://youtu.be/Qb80JX-PuK8
