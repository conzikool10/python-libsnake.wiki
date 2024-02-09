What??? You cant steer around your slithering companion???? Well, it may not have one of those fancy steering wheels, so let's set that up.
The steering is controlled by your arrow keys, the ones that go UP, DOWN, LEFT, and RIGHT.
Add this block of code into your project, just under the start of the game loop, at `run = False`
```
keys = pygame.key.get_pressed()
        if keys[pygame.K_LEFT]:
            snake.steer(Direction.LEFT)
        elif keys[pygame.K_RIGHT]:
            snake.steer(Direction.RIGHT)
        elif keys[pygame.K_UP]:
            snake.steer(Direction.UP)
        elif keys[pygame.K_DOWN]:
            snake.steer(Direction.DOWN)
```
