On this page, I run through some tests on my music app, I tried to ensure my program can't really be broken by a user trying to input some unusual things.

# Blackbox Testing

First I added a feature to stop the user from entering in songs with minus/negative plays, it has to be a positive number above 0

![image](https://github.com/user-attachments/assets/e60139a2-9f11-4b52-a41c-5f47fb05d28c)

Then I added the feature to stop the user from entering in anything but a number, so anything that's a character or symbol, it has to be numeric

![image](https://github.com/user-attachments/assets/0d3442cc-4997-429a-a359-00b5a4e79079)

Removing song feature:

![image](https://github.com/user-attachments/assets/8160615a-3915-46a9-becd-f905a839adad)

Unable to remove a song that doesn't exist within the program:

![image](https://github.com/user-attachments/assets/e94b43e6-5ae3-49a1-b26d-252a33b806e4)

View all songs after adding a song:

![image](https://github.com/user-attachments/assets/e240bdf3-4f56-445d-9244-e6bdf03ad959)

Viewing all songs after emptying the list:

![image](https://github.com/user-attachments/assets/5c1cd583-f608-40fe-b114-49aff12544a9)

Minimum playcount test:

![image](https://github.com/user-attachments/assets/2b2f2938-36eb-47e9-a98f-9fa4529a47fe)

Minimum playcount with no available results test:

![image](https://github.com/user-attachments/assets/b840e4ab-500a-4759-9dc1-98dff74f2b89)

Invalid menu option test:

![image](https://github.com/user-attachments/assets/f3715c48-ec2d-4f65-b804-9519cfa4198f)

Exit app test:

![image](https://github.com/user-attachments/assets/a6a5faee-e517-4990-899f-206055bc360e)
