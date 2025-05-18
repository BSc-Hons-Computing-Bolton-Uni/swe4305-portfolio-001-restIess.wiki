# Project A – Music Streaming App
Project A is a simple music streaming application that manages a small music library. It allows users to add, view, and remove songs, as well as filter them by play count. The system interacts with two classes: MusicApp and Song.

## Design
Use Case Diagram

![image](https://github.com/user-attachments/assets/edf7cf38-26e1-42f7-b1c4-4a085a7f0445)

**Use Cases and Descriptions**

Use Case | Description

Add Song | Allows the user to add a new song to the music library by entering its title, artist, and play count.
Add Song to Library | Internal logic that adds the created song object to the song list.
Display Add Song Confirmation | Confirms to the user that the song has been added to the library.
Remove Song | Prompts the user to enter the title of a song they wish to remove.
Display Remove Error | Informs the user if the specified song does not exist in the library.
Print All Songs | Displays the full list of songs currently in the library.
Print Songs Over Play Count | Prompts the user to enter a number, then filters and displays songs with more than that play count.
Exit Application | Terminates the application.



