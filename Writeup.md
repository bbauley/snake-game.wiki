## What did I build
I built a simple 2D snake game in Rust. If the snake hits a wall or hits itself, then the player loses. Every time the snake eats a fruit, the player gains 10 points. If the player can get ***500 points***, then they win! 

## How does it work
There are 3 main components that are constantly being looked at as the program is running.
* *Render*
  - This piece needs to take care of rendering the window, fruit, and the snake itself.  
* *Update*
  - Forces the snake to keep moving and checks for any snake collisions(fruit, wall, itself). Depending on what the snake collides with, it will do what it needs to accordingly.  
* *Input*
  - Changes the direction of the head of the snake.

## What doesn't work
Everything *works* in the sense that the snake game does what it is supposed to do. The biggest issue that I want to fix is how often it calls the update function. If I called the update function as often as my render function, then the amount of units that I moved needed to be the diameter of the circles. If they weren't the diameter, then they would overlap with each other and it wouldn't look like a snake. If they were the diameter then they're now going A LOT faster and the game is unplayable. The simplest solution I could think of was to keep the units moved the size of the diameter of the circles and call the update function less. The game is playable and it plays like a snake game would but since it's calling the update function less, the gameplay isn't as smooth as it would be if I did call the update function as much as I call the render function.

## Lessons learned
* Good design for your code makes life *significantly* easier. 
  - *Modularity* - Separating code into directories based on what files are related
  - *Readability* - Reading code that says player.collides(fruit) or player.hits_wall() makes it extremely easy to follow what the code is doing.
* Structs can be branched into different implementations depending on what is needed. I found it interesting that I can do the following: <br>
Lets say we have a trait and a struct.....
```
trait GameObject {
  //Functions go here
}

struct Fruit {
 //Variables go here 
}
```
I can have multiple implementations of this struct 
```
impl Fruit {
  //Functions go here
}

impl GameObject for Fruit {
  //Functions go here
}
```
In this case Fruit will have one implementation that is inherited from the GameObject trait and one implementation that only has functions that can work with a Fruit object. I found that really nice in my opinion.


 
