You might want to know how to set up your project to use libsnake. Well, no fear!
Insert this block of code before a game loop to initialize the pygame window and the libraries.
```
pygame.init()
bounds = (300,300)
window = pygame.display.set_mode(bounds)
pygame.display.set_caption("snake")
block_size = 20
snake = Snake(block_size, bounds)
food = Food(block_size,bounds)
font = pygame.font.SysFont('comicsans',60, True)
```
