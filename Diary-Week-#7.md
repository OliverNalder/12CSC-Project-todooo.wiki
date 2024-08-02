## Monday 10th
Today I talked to Mr Ganess about how I could get my progress slider to work by potentially using POST instead of GET. 
I made a new python file creating the account info database which will sort the usernames and passwords of the users using the website of which I late plan to add encryption to. 

I made a new tpl file for the sign up page with two text inputs and a button. I made the max length for both the password and the username 100 characters and the minimum length for a password 8 letter to increase the security as it will be much harder to guess a password that is 8 letters long than one thats for example 3 letters long.

I also played around a little bit with the python side of the slider but I haven't got anything working yet.

I made the text boxes have the "placeholder" tag which allows me to add background text to the text box:
![Screenshot 2024-08-02 210442](https://github.com/user-attachments/assets/d427711f-1a91-49db-bd97-4c049cb6cfe5)


I also started working on a variable that I can send to the tpl file called username_placeholder and password_placeholder which I can use to change what's in the placeholder tag depending on the events like if the account name was already taken as well as I started adding the checker to see if the account already exists:
![image](https://github.com/user-attachments/assets/5556add6-8090-46ce-a2aa-1517160afd1c)



# Thursday:
Finally got signup page working.
Added a line of code that creates a new database per user account that is made.
used os to move the created database into a seperate file.