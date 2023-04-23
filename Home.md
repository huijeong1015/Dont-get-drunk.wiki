# Welcome to the Don't get drunk Wiki!
## **Initial Concept:**
* A drinking game.
* The character is drinking and talking with her friend. Her friend's words showed up in her head (like bubbles, inspired by [Dumbo (1941) - Drunk Scene](https://www.youtube.com/watch?v=71Z8HvUvPjk)).
* To stay sober, the player should pop the word bubbles (inspired by TypeRacer)
* The words fade as the player mistypes
* Bubbles speed up as the level goes up
* Repeat the phrases shown up on the screen
* Rhythm game (replying to the conversation)
* Should type "Cheers!" as soon as it shows up

## **AUG 18, 2022**
* Created a project on Unity

## **SEP 26, 2022**
* Finished drawing background assets
* Added to the Unity scene

![bg](https://user-images.githubusercontent.com/64668622/233816490-947131f4-3d47-4edc-a699-db43894d4784.png)

## **SEP 27, 2022**
* Added beer animation (waving)
* Created a C# script to fill beer

## **OCT 14, 2022**
* Finished drawing bubbles
* Added to the Unity scene
* Created a C# script to initialize and float bubbles (random bubble images at random positions)

![bub1](https://user-images.githubusercontent.com/64668622/233816424-eaa00be1-c3dd-460c-a2cd-a1113dc1642d.png)
![bub2](https://user-images.githubusercontent.com/64668622/233816430-11060697-8187-42a9-a9d3-477872dfdc3c.png)

## **OCT 15, 2022**
* Added a C# function to import words from a wordlist.txt file
* Added words inside the bubbles
* Added an input field --> Problem: when the player submits an input (by clicking enter), the input field must be clicked to restore focus

## **OCT 23, 2022**
* Added popping animation when the user input matches the bubble word

![pop_gif](https://user-images.githubusercontent.com/64668622/233816338-cb79a35f-d403-4253-8ede-45a9fc1026a2.gif)

## **JAN 09, 2022**
* Restore focus on input field --> The issue was that I was using the Unity input field instead of the TMP input field (currently, only the Text Mesh Pro input field exists in Unity)
* Clear input field after user input
* Created a Bubble class in the script --> To increase efficiency
* Changed way of animating bubble pop 

     => before instantiated pop On Destroy of the bubble (destroy after animation) --> object not destroyed error

     => now: deactivate bubble -> animate pop (destroy after animation) -> destroy bubble
* Added fade level (bubble text fades as the user fails) --> Challenging since I did not know which component to use (TMP_Text, TextMeshPro, TextMeshProUGUI, etc.)

## **JAN 10, 2023**
* Organized code (breaking main functions into small functions) --> To increase the readability
* Added score (counting the number of pops)
* Got a font for "Game Over"
* Added On Destroy to beer behaviour --> Empty all the list
* Started adding game states (e.g. game over) - created a boolean and set if statements inside Update

![image](https://user-images.githubusercontent.com/64668622/233816871-3471103c-d0f6-439f-b514-917098f7ce0e.png)

## **JAN 11, 2023**
* Created text animation for the title ([GFTO test animation generator](https://engfto.com/) -> save as GIF -> remove bg -> split GIF -> import as .anim to Unity) --> Challenging to find a good free resource for text animation
* Created menu and game over pages
* Added fill and empty beer transition
* Added SPACE keyboard input to return to the menu/start the game

https://user-images.githubusercontent.com/64668622/233861791-c139a4f3-2fb2-42e5-8cd4-9cfba6df78c1.mp4

## **JAN 12, 2023**
* Added pause screen when the user presses ESC during the game (includes Resume, Menu and Quit buttons) 
* Got fonts for the buttons
* **Issue: destroying/popping all bubbles when returned to the menu (when there is more than 1 bubble) --> Move to TODO

![pause](https://user-images.githubusercontent.com/64668622/233817319-7afd6b8c-66e7-4c5c-be04-bf899ce9ab30.png)

## **JAN 13, 2023**
* Divided game components into three scenes (BgScene, GameScene, MenuScene)
* Created new scripts to match new scenes
* **Resolved the issue from JAN 12

## **JAN 23, 2023**
* Animated key_text in the menu ([GFTO test animation generator](https://engfto.com/) -> save as GIF -> remove bg -> split GIF -> import as .anim to Unity)
* Added a quit button to the menu
* Fixed fill/empty transition issue in the application (worked only in Play Mode)

## **FEB 6, 2023**
* Finished drawing character

![char](https://user-images.githubusercontent.com/64668622/233817265-4bb01246-77fe-4ff0-8dc9-afea49c1daff.png)

## **FEB 11, 2023**
* Created animations for the eye, lip and right arm of the character
* Added Asian glow (increase opacity with failure)

https://user-images.githubusercontent.com/64668622/233861580-c23d27ac-d96b-4a53-88ec-2544690051c2.mp4

## **FEB 17, 2023**
* Added "Level up" text in-game
* Added levels
* Fix the beer transition after the game over

![level_up](https://user-images.githubusercontent.com/64668622/233817385-5ef44860-9f93-4a56-9a35-aab1eba2e4e9.gif)

## **FEB 26, 2023**
* Use PlayerPrefs to save the score
* Add text UI for the scoreboard

## **MAR 18, 2023**
* Implemented scoreboard
* Check unity.player_session_count from player prefs and initialize data (e.g. PlayerNum and LatestScore)
* Added sound effects (e.g. bubble pop, beer)
* Added BGM

![score](https://user-images.githubusercontent.com/64668622/233817484-3005f1f0-74d9-4c96-9d2d-094a51cead77.png)

## **MAR 19, 2023**
* Added dropdown list for BGM selection

https://user-images.githubusercontent.com/64668622/233818169-f46c4fff-3290-40e3-8f36-1b47a1400a56.mp4

## **MAR 20, 2023**
* Added drunk character after the game over

![ezgif com-resize](https://user-images.githubusercontent.com/64668622/233861253-39a24073-42cb-433d-96d8-fd9479b13fa8.png)

## **MAR 22, 2023**
* Exported game in WebGL format
* Changed font for bubble --> To increase readability
* Published it on itch.io: https://pipoyong.itch.io/dont-get-drunk