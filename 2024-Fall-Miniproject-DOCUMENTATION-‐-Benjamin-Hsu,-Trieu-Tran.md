# 2024 Fall Miniproject DOCUMENTATION

After setting up our environments and the Pico itself, we completed the three
exercises as requested.

## DESIGN

For the cloud portion of our miniproject, we decided to use the exercise_game
button press game as our main program that will send and receive data from the
cloud. We chose to utilize the Firebase REST API based on recommendation from
instructors. This allowed us to use Firebase's realtime database which we use to send
and receive data from.

The referenced data that is being transferred is the .json file of the player's
score from the button press game. We used the 'network' python module to
establish a WLAN connection so the Pico can access the internet. We use the
'requests' HTTP module to make POST and GET requests to the Firebase realtime database.

When a player completes a game, the score as well as the signed in user email is
posted to the database. This score can be accessed with our authentication
script [here](https://github.com/bhsu25/2024-mini/blob/main/assignment/identification.py). This script authenticates a user with Google OAuth using provided client secrets which are currently stored on our local machines, verifies if the user's email is authorized, and then fetches and displays data related to that user from a Firebase Realtime Database. It also uploads the user's email to the database and searches for and displays any score data associated with the user. The full video of the authentication process is shown [here](https://drive.google.com/file/d/1hwo9WUEJ-n46bZltFIp5oXiXSKgYYkix/view?usp=sharing)
 
Then, the user can play the game, an example shown [here](https://drive.google.com/file/d/1wVIZT8Bexg3TwemzR8SXbL_KcAGn_M1i/view?usp=sharing). 

You can find the uploaded scores here and verify them with the score ID [here](https://drive.google.com/file/d/125hrPp26YdCGX9RmVv9rX2D9GJYoKOlW/view?usp=sharing)

## Issues & Debugging
We encountered two big issues while developing this project. We had issues with missing dependencies when we were trying to test network features on the Pico. Even after trying to manually install these libraries using the 'pip' command, it still was not working. We eventually tried reinstalling the micropython pico firmware. This led to us finding out that we had installed the firmware for the regular Pico instead of the Pico W which had wireless support. Our code's network functions worked smoothly after installing the correct firmware.

The second issue was the question of how to let a user login with their google account. We weren't able to install the google authentication packages through Thonny onto the Pico due to some unknown error. We chose to create a separate python script to handle authentication to verify the user before being able to play the game.