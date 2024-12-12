# Welcome to the User Guide for my Bucket List App!
For my Data Representation and Querying module, I've made a bucket list application. The user can use the app to log wishes to their own bucket list, edit or delete said wishes.
<br>
I have a static colour for the background throughout the entire app for consistency, with a navigation bar at the top of the page to allow for seamless routing throughout all the pages of the app.
<br>

## Page 1 - Home Page
![Screenshot 2024-12-09 225035](https://github.com/user-attachments/assets/09652180-7f22-4f86-92cc-19d206892c00)
This is the home page, which greets the user every time the app is opened. It gives a brief explanation as to the use of the app. There are some example pictures displayed at the bottom of the page that might inspire the user. For the entirety of the application, I imported a new font family for a new look, which is in the index.css file.
<br>
<br>
![image](https://github.com/user-attachments/assets/d63cf4f9-9e66-40f0-a841-a01a0e486299)
 Also, I have added a light mode/ dark mode button on the navigation bar which changes the colours of the navigation bar depending on what the user chooses.
<br><br>

## Page 2 - Ideas Page
![image](https://github.com/user-attachments/assets/7012150a-8763-4213-a169-7aa994a1a307)
This here is the ideas page I included in my app. The ideas page is there to hopefully inspire the user as to what to add to their bucket list. Each idea has a picture and description to match, hinting further at what they could add. I used Bootstrap for the layout of the ideas, to create a visually appealing and clean layout.
<br><br>

## Page 3 - Add Wish
![image](https://github.com/user-attachments/assets/dfda741a-e7bb-4697-8d62-51a7d9cb39bd)
Here is where the user can add their desired wish to their bucket list. The form asks for the wish title, date it's been added, a description of said wish and an image corresponding to the wish being added. The wish description box can change in size dynamically so the user can see what they type, no matter how much they type./ I changed the colour of the background of the input boxes to make it more visually appealing and changed the Edit button to green to match the theme.

## Page 4 - Main Page
![image](https://github.com/user-attachments/assets/3d4b1440-f313-4869-b980-bb8f8897ed81)
The Main Page is the page used to display each of the bucket list items. It displays each wish in the order: title, picture, date added, description, edit button, delete button. The title uses the bold class of the font family to indicate it's a new wish. The delete is last as it shows a close to the wish. 

## Page 5 - Edit Page
![image](https://github.com/user-attachments/assets/334d6c88-914e-4083-8e3f-8bf96657588e)
This is the edit page, which only appears if the user clicks the edit button on one of the bucket list wishes. It displays the current information about selected wish, but allows the user to edit any part of the wish. The Edit button is also green as to match with the theme of the app.

