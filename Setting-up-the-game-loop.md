Setting up your game loop is easy, like a piece of cake!
First off create a WHILE loop, and set it up to close the game.
```
run = True
while run:
    pygame.time.delay(100)

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            run = False
```
