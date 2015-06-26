Welcome to the android-pou-waterhop wiki!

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

## [Wireframes](http://ninjamock.com/s/ojyvwg)