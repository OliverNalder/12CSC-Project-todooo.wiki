## Monday (17/06/2024)
Today I worked on my delete button. My first idea was to have a delete button on the main Todo list page next to the edit button but I couldn't have the id data on the button which would be used to find the correct task in the database. Instead of this, I decided to move my delete button to the edit page where the id would already be in the url to the site, this way I was able to grab the id for the line of code which deleted the task in the database but I was also having a problem with the line that deleted it as I wrote it wrong. In the afternoon I talked to my client about this problem and also the location of the delete button and he said he preferred the button to be in the edit page because of accidently pressing the button in the todo page would delete the task so there is some security now to prevent this.

## Tuesday
Today I started working on the description part of each task, it will allow more in-depth descriptions of each task. This required me to create a new category in the database.

## Thursday
Today I finished the delete button 

## Friday
Today I did more work on the description, I worked on the button as well as adding a placeholder for the text box. Today I also started working on the sorting function with these buttons:
![image](https://github.com/user-attachments/assets/9885baba-a21a-4cad-9064-a933d3f2f1a3) 
![image](https://github.com/user-attachments/assets/516b9081-d69b-4b7a-b729-769c071ea79e)

I am going the use a global variable with the sorting which saves it so if the user changes page then goes back to the to do list page, the order will still be correct.

