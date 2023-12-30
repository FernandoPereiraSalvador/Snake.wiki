# Snake Game Code Deep Dive

Welcome to the Snake Game Wiki! This section delves into the intricacies of the Snake Game code, focusing on the crucial components that may pose challenges or require deeper understanding.

## 1. Main Game Loop

The main game loop is the heartbeat of the Snake Game, driving the entire gameplay. It's a continuous loop that performs crucial functions to ensure a responsive and dynamic gaming experience. Let's break down the components of this pivotal section:

```
while True:
    events = pygame.event.get()

    for event in events:
        # Event handling logic

    if not game.in_menu and not game.game_over:
        # Snake movement, collision detection, and more

    if game.game_over:
        # Display death menu and handle events
```

### Components
#### 1.1 Event Handling
```
events = pygame.event.get()

for event in events:
    # Event handling logic
```
In this section, the code captures various events, such as key presses, mouse movements, and window closures. The pygame.event.get() method retrieves a list of all the events that have occurred since the last time it was called. The subsequent loop then iterates through these events, allowing the game to respond to user inputs or other external stimuli.

#### 1.2 Game State Updates
```
if not game.in_menu and not game.game_over:
    # Snake movement, collision detection, and more
```
This conditional block ensures that game state updates occur only when the game is neither in a menu nor in a game-over state. Here, you'd find logic related to the snake's movement, collision detection with the game boundaries or itself, and other dynamic elements of the game. It's the core area where the game's mechanics are executed.

#### 1.3 Game Over Handling
```
if game.game_over:
    # Display death menu and handle events
```
When the game detects that it's in a "game over" state, this section handles actions related to displaying a death menu and responding to user input. It typically involves options like restarting the game or exiting.

## 2. Snake Movement and Collision Detection
The snake's movement and collision detection are fundamental aspects of the Snake Game's core mechanics. Let's delve into the details of these components, with a focus on the underlying formulas:

```
# Snake movement logic
game.snake.move()

# Collision detection logic
if any(game.snake.body[0] == segment for segment in game.snake.body[1:]) or (
        game.snake.body[0][0] < CELL_SIZE
        or game.snake.body[0][0] >= SCREEN_WIDTH - CELL_SIZE
        or game.snake.body[0][1] < CELL_SIZE
        or game.snake.body[0][1] >= SCREEN_HEIGHT - CELL_SIZE
):
    # Game over logic
```
#### 2.1 Snake Movement Logic
The move method of the snake class is responsible for updating the position of each segment of the snake. The movement is based on the current direction the snake is facing. Here's a simplified explanation of the movement logic:

```
# Move the head of the snake based on its current direction
new_head_x = game.snake.body[0][0] + CELL_SIZE * game.snake.direction[0]
new_head_y = game.snake.body[0][1] + CELL_SIZE * game.snake.direction[1]

# Insert the new head at the beginning of the snake's body
game.snake.body.insert(0, (new_head_x, new_head_y))

# Remove the last segment to maintain the snake's length
if not growing:
    game.snake.body.pop()
```
- The new position of the snake's head is calculated by adding the current position to the product of the direction vector and the cell size. This ensures that the snake moves in increments of the cell size.

- The new head position is inserted at the beginning of the snake's body, effectively moving the snake forward.

- If the snake is not growing (i.e., it did not eat an apple), the last segment is removed to maintain the snake's length.

#### 3.2 Collision Detection Logic

The collision detection logic ensures that the snake does not collide with itself or go beyond the game boundaries. It's crucial for maintaining the game's integrity and providing a challenging experience.

```
# Check if the head collides with any other segment of the snake's body
if any(game.snake.body[0] == segment for segment in game.snake.body[1:]):

# Check if the head goes out of the game boundaries
if (
        game.snake.body[0][0] < CELL_SIZE
        or game.snake.body[0][0] >= SCREEN_WIDTH - CELL_SIZE
        or game.snake.body[0][1] < CELL_SIZE
        or game.snake.body[0][1] >= SCREEN_HEIGHT - CELL_SIZE
):
    # Game over logic
```
- The first condition checks if the head of the snake (the first element in the body list) collides with any other segment in the snake's body. If there is a collision, it indicates that the snake has bitten itself, resulting in a game over.

- The second condition checks if the head goes beyond the game boundaries. If the head's x or y coordinate is outside the permissible range, it triggers the game over logic.

#### 2.3 Formulas Summary
Snake Movement Formula:
```
new_head_x = game.snake.body[0][0] + CELL_SIZE * game.snake.direction[0]
new_head_y = game.snake.body[0][1] + CELL_SIZE * game.snake.direction[1]
```
- `new_head_x` : New x-coordinate of the snake's head.
- `new_head_y` : New y-coordinate of the snake's head.

Collision Detection Formulas:

1. Self-Collision Check:

```
any(game.snake.body[0] == segment for segment in game.snake.body[1:])
```
- Checks if the head collides with any other segment in the snake's body.

2. Boundary Collision Check:

```
game.snake.body[0][0] < CELL_SIZE
or game.snake.body[0][0] >= SCREEN_WIDTH - CELL_SIZE
or game.snake.body[0][1] < CELL_SIZE
or game.snake.body[0][1] >= SCREEN_HEIGHT - CELL_SIZE
```
- Checks if the head goes out of the game boundaries.

## 3.Apple Eating and Growth
The mechanism of apple eating and the snake's growth is a crucial aspect of the Snake Game. Let's explore the details of how the game handles the consumption of apples and the subsequent growth of the snake:

```
# Apple eating and growth logic
if game.snake.body[0] == game.food.position:
    game.snake.grow()
    game.food_count += 1
    # Sound effects and apple repositioning code
```
#### 3.1 Apple Eating Logic
```
if game.snake.body[0] == game.food.position:
    # ...
```
This condition checks whether the head of the snake coincides with the position of the apple. If the snake's head and the apple's position are the same, it signifies that the snake has successfully consumed the apple, triggering the subsequent actions.

#### 3.2 Snake Growth Logic
```
game.snake.grow()
````
The grow method of the snake class is called when the snake eats an apple. This method is responsible for adding a new segment to the snake's body, effectively increasing its length. The growth logic involves appending a new segment to the end of the snake's body.

#### 3.3 Apple Count Update
```
game.food_count += 1
```
After successfully eating an apple, the game updates the apple count. This count is typically displayed on the game screen to provide feedback to the player regarding their progress or score.

#### 3.4 Additional Considerations
Sound Effects
While not explicitly mentioned in the provided code snippet, game developers often include sound effects to enhance the gaming experience. The playing of an apple-eating sound effect could add an auditory dimension to the game, making it more engaging.

Apple Repositioning
After the snake eats an apple, the game often repositions the apple to a new random location. This ensures that the game remains challenging, and the player cannot predict the apple's location in subsequent rounds.

#### 3.5 Summary
The process of apple eating and snake growth involves:

1. **Detection of Apple Consumption:** Checking if the snake's head coordinates match the apple's position.
2. **Snake Growth:** Adding a new segment to the snake's body.
3. **Apple Count Update:** Incrementing the apple count.
4. **Optional Sound Effects:** Enhancing the gaming experience with auditory feedback.
5. **Optional Apple Repositioning:** Increasing the game's challenge by relocating the apple.

## 4. Drawing the Game
The process of drawing the game involves rendering the current game state on the screen. This includes displaying the snake, the apple, the game grid, and any other relevant elements. Let's delve into the details of how the game drawing is accomplished:

```
# Drawing the game logic
def draw(screen, game):
    # Fills the screen with a white color
    screen.fill((255, 255, 255))

    # Drawing the boxes
    for x in range(0, SCREEN_WIDTH, CELL_SIZE):
        for y in range(0, SCREEN_HEIGHT, CELL_SIZE):
            if (x // CELL_SIZE + y // CELL_SIZE) % 2 == 0:
                pygame.draw.rect(screen, GRID_COLOR_LIGHT, (x, y, CELL_SIZE, CELL_SIZE))
            else:
                pygame.draw.rect(screen, GRID_COLOR_DARK, (x, y, CELL_SIZE, CELL_SIZE))

    # Drawing the frame of the game
    pygame.draw.rect(screen, FRAME_COLOR, (0, 0, SCREEN_WIDTH, CELL_SIZE))
    pygame.draw.rect(screen, FRAME_COLOR, (0, 0, CELL_SIZE, SCREEN_HEIGHT))
    pygame.draw.rect(screen, FRAME_COLOR, (0, SCREEN_HEIGHT - CELL_SIZE, SCREEN_WIDTH, CELL_SIZE))
    pygame.draw.rect(screen, FRAME_COLOR, (SCREEN_WIDTH - CELL_SIZE, 0, CELL_SIZE, SCREEN_HEIGHT))

    # Draw the apple counter in the upper left corner.
    # ...

    # Draw record counter in the upper left corner
    # ...

    # Draw sound button if deactivated or not
    # ...

    # Drawing the snake
    for i, segment in enumerate(game.snake):
        if i == 0:
            # Draw the head of the snake
            # ...

            # Draw the eyes of the snake's head
            # ...

        else:
            # Draw the rest of the snake segments
            # ...

    # Draw the resized image of the apple in the position of the food.
    # ...
```

#### 4.1 Drawing the Game Grid
```
for x in range(0, SCREEN_WIDTH, CELL_SIZE):
    for y in range(0, SCREEN_HEIGHT, CELL_SIZE):
        if (x // CELL_SIZE + y // CELL_SIZE) % 2 == 0:
            pygame.draw.rect(screen, GRID_COLOR_LIGHT, (x, y, CELL_SIZE, CELL_SIZE))
        else:
            pygame.draw.rect(screen, GRID_COLOR_DARK, (x, y, CELL_SIZE, CELL_SIZE))
```
This code snippet draws the grid of the game by iterating through each cell in the game window. It alternates between drawing light and dark-colored rectangles, creating a checkerboard pattern. This visual grid enhances the game's appearance and provides a clear structure.

#### 4.2 Drawing the Game Frame
```
pygame.draw.rect(screen, FRAME_COLOR, (0, 0, SCREEN_WIDTH, CELL_SIZE))
pygame.draw.rect(screen, FRAME_COLOR, (0, 0, CELL_SIZE, SCREEN_HEIGHT))
pygame.draw.rect(screen, FRAME_COLOR, (0, SCREEN_HEIGHT - CELL_SIZE, SCREEN_WIDTH, CELL_SIZE))
pygame.draw.rect(screen, FRAME_COLOR, (SCREEN_WIDTH - CELL_SIZE, 0, CELL_SIZE, SCREEN_HEIGHT))
```
This section draws the frame of the game, creating a border around the gameplay area. It consists of rectangles placed at the edges of the screen, effectively framing the playable space and providing visual boundaries.

#### 4.3 Drawing the Snake
```
for i, segment in enumerate(game.snake):
    if i == 0:
        # Draw the head of the snake
        # ...

        # Draw the eyes of the snake's head
        # ...

    else:
        # Draw the rest of the snake segments
        # ...
```
This part of the code is responsible for rendering the snake on the screen. It iterates through each segment of the snake, distinguishing between the head and the body segments. The head is usually drawn differently to highlight its position, and the eyes are often added to enhance the visual representation.

## 5. Menus
Menus play a vital role in the overall user experience of a game, providing a means for players to navigate, initiate actions, and understand game information. The Snake Game includes two main menus: the start menu and the death menu.

#### 5.1 Start Menu
The start menu is displayed at the beginning of the game and is responsible for presenting essential information to the player before the actual gameplay begins. Let's examine the components and logic involved in the start menu:

```
# Main game loop
while True:
    # ...
    if game.in_menu:
        start_game = menu(screen, events)
        if start_game:
            game.in_menu = False
    # ...
```
##### 5.1.1 Start Menu Activation
The start menu is activated when game.in_menu is True. This variable is typically set to True at the beginning of the game or when the player encounters a game over scenario.

##### 5.1.2 Calling the Menu Function
The menu function is called within the game loop when the player is in the start menu. It takes the current screen and a list of events as parameters.
```
start_game = menu(screen, events)
```
##### 5.1.3 Start Button Interaction
The start menu typically includes a "Start Game" button that the player can interact with. The menu function detects mouse clicks and checks if the click occurred within the bounds of the start button.

```
# Handle mouse click events
for event in events:
    if event.type == pygame.MOUSEBUTTONDOWN:
        if button_rect.collidepoint(event.pos):
            return True
```
If the player clicks within the defined bounds of the start button, the menu function returns True, indicating that the game should transition from the start menu to the gameplay.

#### 5.2 Death Menu
The death menu is presented when the player loses the game. It provides information about the player's performance in the concluded round and offers the option to restart the game. Let's explore the components of the death menu:

```
# Main game loop
while True:
    # ...
    if game.game_over:
        save_record(game.food_count)
        time.sleep(0.5)
        restart_game = dead_menu(screen, events, game)
        if restart_game:
            game.game_over = False
            game.food_count = 0
            game.snake.reset()
    # ...
```
##### 5.2.1 Activation on Game Over
The death menu is activated when game.game_over is True. This variable is typically set to True when the snake collides with itself or the game boundaries.

##### 5.2.2 Calling the Death Menu Function
Similar to the start menu, the dead_menu function is called within the game loop when the player encounters a game over scenario. It takes the current screen, a list of events, and the game instance as parameters.

```
restart_game = dead_menu(screen, events, game)
```
##### 5.2.3 Restart Button Interaction
The death menu typically includes a "Restart Game" button. The dead_menu function detects mouse clicks and checks if the click occurred within the bounds of the restart button.

```
# Handle mouse click events
for event in events:
    if event.type == pygame.MOUSEBUTTONDOWN:
        if button_rect.collidepoint(event.pos):
            return True
```
If the player clicks within the defined bounds of the restart button, the dead_menu function returns True, indicating that the player wishes to restart the game.

## 6. Snake Class
The Snake class represents the main character in the Snake game and manages its behavior and state. It is responsible for controlling the snake's movement, direction, growth, and resetting to its initial state.

#### Attributes
- **body (list):** A list of coordinates (x, y) representing the segments of the snake's body.
- **direction (tuple):** The current direction in which the snake is moving.

#### Methods
##### __init__
```
def __init__(self):
    # Initializes a new instance of the Snake class.
    # ...

    # Coordenadas iniciales
    initial_x = (SCREEN_WIDTH // 2 // CELL_SIZE - 4) * CELL_SIZE
    initial_y = (SCREEN_HEIGHT // 2 // CELL_SIZE) * CELL_SIZE

    self.body = [(initial_x, initial_y)]

    self.direction = (1, 0)

    # Le añadimos un segmento extra para que comienze con 2
    self.grow()
```
The constructor initializes a new snake instance with a single segment in the middle of the screen, facing right. It also adds an extra segment to start the game with a length of 2.

##### reset
```
def reset(self):
    # Resets the snake to its initial state.
    # ...

    # Coordenadas iniciales
    initial_x = (SCREEN_WIDTH // 2 // CELL_SIZE - 4) * CELL_SIZE
    initial_y = (SCREEN_HEIGHT // 2 // CELL_SIZE) * CELL_SIZE

    self.body = [(initial_x, initial_y)]
    self.direction = (1, 0)
    self.grow()
```
The reset method sets the snake back to its initial state, which includes a single segment in the middle of the screen and facing right.

##### move
```
def move(self):
    # Moves the snake one step in its current direction.
    # ...

    # Calculate the new coordinates for the head of the snake based on its current direction.
    new_head = (
        (self.body[0][0] + self.direction[0] * CELL_SIZE) % SCREEN_WIDTH,
        (self.body[0][1] + self.direction[1] * CELL_SIZE) % SCREEN_HEIGHT
    )

    # Update the snake's body by replacing the old head with the new head.
    self.body = [new_head] + self.body[:-1]
```
The move method updates the snake's position by moving one step in its current direction. It calculates the new coordinates for the head based on the current direction and updates the entire body accordingly.

##### change_direction
```
def change_direction(self, new_direction):
    # Changes the snake's direction of movement.
    # ...

    if new_direction[0] * -1 != self.direction[0] or new_direction[1] * -1 != self.direction[1]:
        self.direction = new_direction
```
The change_direction method allows the snake to change its direction of movement, provided the new direction is not opposite to the current direction.

##### grow
```
def grow(self):
    # Makes the snake grow by adding a new segment to the end of its body.
    # ...

    self.body.append(self.body[-1])
```
The grow method increases the length of the snake by adding a new segment to the end of its body.

##### __iter__
```
def __iter__(self):
    # Returns an iterator for the Snake's body segments.
    # ...

    return iter(self.body)
```
The __iter__ method allows iterating over the snake's body segments.

## 7. Food Class
The Food class represents the food items that appear randomly on the screen. Its main responsibility is to manage the position of the food within the playing area.

#### Attributes
- **position (tuple):** Represents the current position of the food item.

#### Methods
##### __init__
```
def __init__(self):
    # Initializes a new instance of the Food class.
    # ...

    self.position = None
    self.randomize_position()
```
The constructor initializes a new food instance with a random position on the screen.

##### randomize_position
```
def randomize_position(self):
    # Generates a random position for the food within the playing area.
    # ...

    max_x = (SCREEN_WIDTH - 2 * CELL_SIZE) // CELL_SIZE
    max_y = (SCREEN_HEIGHT - 2 * CELL_SIZE) // CELL_SIZE
    self.position = (random.randint(1, max_x) * CELL_SIZE, random.randint(1, max_y) * CELL_SIZE)
```
The randomize_position method generates a random position for the food within the playable area of the game board.



