# Saloon Crawl

### Play the game
[Download the latest build](../../releases/latest)


Demonstration Video with Commentary:
[![Watch the Demo](https://github.com/user-attachments/assets/4af2e11d-2e16-4e48-abb9-ad832251a581)](https://drive.google.com/file/d/12shy3368q5HV_qUepFbxUWT0CMwtfMGt/view?usp=sharing)


## Summary
Saloon Crawl is a 2D side-scrolling auto runner game made for mobile devices. Developed in Unity and coded in C# with a team of three people, including myself.
The player takes control of a cowboy with the goal of getting as high of a score as possible whilst running through saloons and desert, whilst avoiding obstacles and enemies.
This is done through movement with the character being able to run, jump, slide and kick objects out of his way.
But he still has enemies to deal with. Not to worry, the cowboy is carrying a gun that he can use to shoot them or he can kick those previously mentioned objects into the enemies and kill them that way.
He also has coins to collect that will add to his score that run.


#### Main Character:  


<img width="180" height="205" alt="image" src="https://github.com/user-attachments/assets/f354eced-e142-418a-af97-0ae7f974ffcf" />  

#### Obstacles:
Cactus &emsp; &emsp; &emsp; &emsp; &emsp; Bar Stool

<img width="117" height="131" alt="image" src="https://github.com/user-attachments/assets/a5eba043-2ff5-4a36-acdb-418a1156b783" /> &emsp; <img width="196" height="104" alt="image" src="https://github.com/user-attachments/assets/38edbb15-1053-41e5-966a-0b7dcf213449" />


#### Enemies:
Zombie &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; Bandit

<img width="144" height="158" alt="image" src="https://github.com/user-attachments/assets/08ec8864-fe1f-43bf-a0b1-d33901a16774" /> &emsp; <img width="161" height="158" alt="image" src="https://github.com/user-attachments/assets/48231030-fcdc-4855-87a0-cf1af089e2a6" />




## Controls

This is a mobile game so we have made use of several mobile specific features i.e.

### Swipe Controls

Used for movement. Swipe Direction:

Up - Jump &emsp; &emsp; &emsp; &emsp; &emsp;Down - Slide &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp;Right - Kick


<img width="133" height="142" alt="image" src="https://github.com/user-attachments/assets/be4f5fe7-e0a6-4664-8488-b18007063bc4" /> &emsp; <img width="296" height="133" alt="image" src="https://github.com/user-attachments/assets/68774ab1-70af-4d4f-ae82-37d1370fca69" />
&emsp; <img width="244" height="129" alt="image" src="https://github.com/user-attachments/assets/0df7d782-62af-4ee0-96c8-b0ab48a8550f" /> &emsp; <img width="406" height="123" alt="image" src="https://github.com/user-attachments/assets/112578dc-66f4-4d40-b8bb-6a0e078162e3" />
Tap - Shoot at point on screen.


We also made use of some other input methods mainly the accelerometer and multi-touch.  
Accelerometer - Used to stop checking the terrain ahead.  
Multi-touch - Used to zoom in and out of the next terrain that the player is moving towards.  
Dragging - allows the player to move the camera around while viewing the next terrain.  
![Accelerometer](https://github.com/user-attachments/assets/82da9432-865c-4854-ad8d-82795581694e)


## UI/UX

A challenge with developing on mobile is that there are several different screen sizes out their for mobile phones so we designed the UI in mind to scale with any screen size.  
We use symbols instead of words to represent menu information as this means any language can use the menu.  
The buttons are also placed in easy to reach parts of the screen suzh as the centre or corners.  
For UX we have:  
Added animations to the menus to make them engaging.  
Vibrations when pressing buttons to give them a more tactile feel.  
Music and sound effects to make the game feel more alive.  
All player actions also have sound giving greater feedback on input.  
There is also vibration on death to add greater impact

Google Pixel 5 &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; Samsung Galaxy Note 20 Ultra 5 

<img src="https://github.com/user-attachments/assets/e7bd9e96-9b23-4e3b-8498-4671f3446431" width="400"> &emsp; <img width="462" height="225" alt="image" src="https://github.com/user-attachments/assets/3a9f95de-145e-486b-83e2-c2b60dd34a2a" />
&emsp; <img width="421" height="318" alt="image" src="https://github.com/user-attachments/assets/9069e1b5-599c-4ae1-9948-3331cf5bbaa2" /> Apple iPad Pro 12.9

## Object Pooling
As the game is made for mobile devices it has to be optimised as mobile devices aren't very powerful. To accomplish this we implemented object pooling into the game where we simply reuse objects that are no longer on screen.  
This GIF should demonstrate that.

![Pooling](https://github.com/user-attachments/assets/7c961dc8-6865-4b4e-aba0-e2844de84a10)

## Saving

As an engagement mechanic we keep track of the player's high score and the number of enemies they kill per run. This keeps the player motivated to play the game and try to beat their previous scores.

<img width="428" height="239" alt="image" src="https://github.com/user-attachments/assets/7e1352a9-7166-45e9-bb9a-3c2f08942372" /> &emsp; <img width="458" height="239" alt="image" src="https://github.com/user-attachments/assets/98547581-c3a8-4cdf-8469-53b912b58229" />

















 





