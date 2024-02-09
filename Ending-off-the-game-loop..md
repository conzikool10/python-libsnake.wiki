Now you may think " My game doesn't work properly!! " Well, because we haven't actually made the game yet, so let's go and do that.
Hold your hats, this will be a long one.
Now, we first need to add the snake's `move()` function, its `check_for_food()` function, and what will happen when the snake collides with itself or the wall.
Making the snake move is easy, we just have to place down this function:
```
snake.move()
```
This function is self explanatory, It allows the snake to move.
Now add in the food check function, making sure to put `food` in the function argument, as so:
```
snake.check_for_food(food)
```
Now let us add in the large `if` loop responsible of handling the game over elements:
```
if snake.check_bounds() == True or snake.check_tail_collision() == True:
        text = font.render('Game Over', True, (255,255,255))
        window.blit(text, (20,120))
        pygame.display.update()
        pygame.time.delay(1000)
        snake.respawn()
        food.respawn()
```
Now lets use `window.fill()` to fill in the background color. I'll use a nice black color:
```
window.fill((0,0,0))
```
Now let's make our game our game.  Use `snake.draw()` and `food.draw()` to draw the snake and the food, both using the arguments `pygame` and `window`.
```
snake.draw(pygame, window)
food.draw(pygame, window)
```
Finally flip the pygame display at the end of the code.
```
pygame.display.flip()
```

Congratulations! Load your main python file and you should have a fully functioning snake game!
And remember, You are able to extend the game into MANY things! Here are some ideas:
Snake RPG
2 Player Snake
Snake Platformer
This project is completely open source, and you are allowed to fork, and make it your own, or fork, and contribute and help add new features to python-libsnake!