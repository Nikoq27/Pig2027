# PIG
 
You against a friend. You move first, then your friend's turn
 
## How to play
 
1. Click roll and you can keep clicking it until you either roll a '1' or you press hold which saves the score
2. Alternate turns with your friend and try to win
3. Someone wins when they score up to the target number
 
## What I added
 
- Win condition for either player (Used variables instead of using two if-statements so it is one if-statement that can be interchanged for either player)
- Adjustable target score that locks when starting game using textfield (It is a topic that we haven't learnt yet, but I can explain how it works and what it does)
- Reset button after a win & disabled other buttons once game is over (Used !gameIsOver{} to disable buttons once game is actually over)
- Win credits (e.g "PLAYER ONE WINS") (Used V-Stacks & H-Stacks to create text right where I want it on the screen)
- Added a double dice feature where the players can pick to play with either one or two dices (Turned )
- Added a feature where in double dice mode, you can only lose your score if both dice match (e.g 4 and 4, 5 and 5, 1 and 1)
 
## Credits
 
- The starting game was written by Mr. Gordon.
- Used Gemini to fix broken code/ errors

## How it works

I added a adjustable target score which locks when starting game by:

- Creating a value for WinningScore
- Setting the original WinningScore value to be 100
- Creating a textfield that changes what WinningScore is 
- Creating a text that tells the player what the textfield does and changes
- Creating a disable line at the end of the textfield that stops the player from changing the WinningScore mid-game


##Testing updates

1. 

Test: Image location

Chosen input: Used a HStack to make the "party poppers" image where I want it.

Should happen: Puts the images on both sides of the "PLAYER 1 WINS/PLAYER 2 WINS" text

Did happen: Puts the images on both sides of the "PLAYER 1 WINS"/"PLAYER 2 WINS" text

STATUS: SUCCESS

2. 

Test: Textfield 

Chosen input: Any number 

Should happen: It should change the winning score to be whatever number is in the textfield box

Did happen: Changed the winning score to be whatever number is in the textfield box

Status: SUCCESS

3.

Test: Total player wins text and variable under player scores

Chosen input: Won for player 1 multiple times

Should happen: It should change the P1 total wins up by 1 every time that player wins

Did happen: Changed the P1 total wins up by 1 every time that player wins

STATUS: SUCCESS

4. 

Test: Adding another dice

Chosen input: Adding a button that adds another die

Should happen: When one clicks that button, another dice should show up with added score and added risk

Did happen: Another dice showed up with added score and added risk

STATUS: SUCCESS

5. 

Test: Fixing rolling mechanic

Chosen input: Rolling the dice with only 1 die

Should happen: Gives the score for only 1 die (e.g 1-6)

Did happen: Gives the score for only 1 die (e.g 1-6)

Status: SUCCESS

6. 

Test: Double dice feature where player only loses when rolling doubles

Chosen input: Playing with 2 dice and playing with a single die

Should happen: The player only loses when both dies match and nothing should change with a single die

Did happen:The player only lost when both dies matched and nothing happened with a single die

Status: SUCCESS


