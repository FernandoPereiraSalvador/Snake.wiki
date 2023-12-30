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

