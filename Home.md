Welcome to the android-pou-waterhop wiki!

# The application purpose

The purpose of the application is to automate playing the Pou Water Hop game. The ultimate goal is to create a robot that plays the Pou Water Hop game. But prior to that, the robot role will be reduced to monitoring the gameplay state by using smartphone's camera and a human will be responsible for performing any necessary actions to make game progress.

Therefore the application monitors the Pou Water Hop game and decides about the next move. Then a human makes the move and the process repeats.

The application is responsible for taking screenshots from another device on which Pou Water Hop game is on. Then it parses the image in order to figure out the current game state. Now it decides about the next move and notifies a human. After that it waits for confirmation that the move was done.

# Pou Water Hop game overview

## The game in glance
![The Water Hop game screenshot](http://i.ytimg.com/vi/LPGUOKEiFhE/maxresdefault.jpg)
[GamePlay](https://www.youtube.com/watch?v=Y2Wd9bkMqgo)

## Game description
Pou jumps on pontoons. He has limited time and wants to travel as far as possible. However, there are scattered holes that Pou has to jump over. There are also coins to gather and watches that increase remaining time.

## Possible priorities
* Travel distance
* Money gathering

## Possible moves
* Jump accross one pontoon
* Jump accross two pontoons
* Do nothing

## Possible states and moves
| Slot 1| Slot 2 | Jump 1 | Jump 2 | Better move |
|-------|--------|:------:|:------:|:-----------:|
| Empty | Empty  | Yes    | Yes    | Jump 2      |
| Empty | Hole   | Yes    | No     | Jump 1      |
| Empty | Coin   | Yes    | Yes    | Jump 2      |
| Empty | Clock  | Yes    | Yes    | Jump 2      |
| Hole  | Empty  | No     | Yes    | Jump 2      |
| Hole  | Hole   | N/A    | N/A    | N/A         |
| Hole  | Coin   | No     | Yes    | Jump 2      |
| Hole  | Clock  | No     | Yes    | Jump 2      |
| Coin  | Empty  | Yes    | Yes    | **?**       |
| Coin  | Hole   | Yes    | No     | Jump 1      |
| Coin  | Coin   | Yes    | Yes    | Jump 2      |
| Coin  | Clock  | Yes    | Yes    | **?**       |
| Clock | Empty  | Yes    | Yes    | **?**       |
| Clock | Hole   | Yes    | No     | Jump 1      |
| Clock | Coin   | Yes    | Yes    | **?**       |
| Clock | Clock  | Yes    | Yes    | Jump 2      |