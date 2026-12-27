# Lecture 0: Pong

Pong is one of the simplest games to look at: two paddles, one ball, a score, and a screen. Yet building it introduces many of the ideas used in much larger 2D games. A moving character, a projectile, a collision, a score, and a menu are all small examples of problems that appear in platformers, action games, puzzle games, and many other genres.

This tutorial uses Pong to explain the foundations of 2D game development with **Lua** and **LÖVE2D**. The goal is not just to memorize API calls. It is to understand why a game needs each part, how the parts work together, and how a small example can grow into a more complete game.

## What You Will Learn

By the end of this tutorial, you should understand:

- The roles of Lua and LÖVE2D, and how a LÖVE2D project starts.
- How a game loop processes input, updates the world, and draws a frame.
- How 2D screen coordinates work in LÖVE2D.
- Why a game may use a virtual resolution and nearest-neighbor filtering.
- How to draw shapes and text, choose colors, and load a custom font.
- How to move objects with velocity and delta time (`dt`).
- How to keep moving objects inside the play area.
- How classes and objects help organize game entities in Lua.
- How AABB collision detection works and why collision response must reposition objects.
- How scores, serves, and game phases can be represented with a simple state machine.
- How sound effects and window resizing fit into a LÖVE2D project.

## 1. Why Start with Pong?

When people decide to learn game development, they often have larger games in mind: platformers, role-playing games, or action games. Starting with one of those games can be overwhelming because many systems have to work together before the result feels playable.

Pong gives us a smaller starting point without removing the important ideas. Its visible elements are simple:

- Two rectangular paddles that the players can move.
- A small ball that travels across the screen.
- Top and bottom boundaries that make the ball bounce.
- Left and right boundaries that determine when a player misses.
- A score that records the result of each rally.

Those elements lead naturally to the central problems of 2D game programming. We need to read input to move the paddles, update positions so the ball travels, detect collisions so it can bounce, track the score, and draw the current result. Sound effects can then make those events easier to recognize and more satisfying.

The important point is that Pong is not useful only because it is easy to reproduce. It is useful because its small set of rules exposes a large part of the basic structure of a 2D game.

## 2. Lua and LÖVE2D: The Two Main Tools

Before writing the game, it helps to understand which tool is responsible for which job.

### 2.1 Lua is the programming language

**Lua** is a lightweight scripting language. Its name is the Portuguese word for "moon." In this project, Lua describes the game's rules and behavior: where objects are, how they move, what happens when a key is pressed, and what should happen after a collision.

Lua is often used as an embedded scripting language in game engines. It is flexible and lightweight, and its table type makes it convenient to group related data.

A few language details are enough to follow the examples in this tutorial:

```lua
-- This is a comment.

-- A variable without `local` is global.
message = 'Hello'

-- A local variable is limited to its scope.
local name = 'Pong'

-- `function` begins a function definition.
function greet(text)
    print(text)
end

-- Call the function with parentheses.
greet(message .. ', ' .. name)
```

The main details to notice are:

- `--` begins a single-line comment.
- `local` declares a local variable. A variable declared without `local` is global.
- `function` begins a function definition, and `end` closes it.
- Lua uses `end` to close other blocks as well, including `if` statements and loops.
- The `..` operator joins strings together.
- Strings can use either single or double quotation marks.
- Parentheses are used when calling a function.

For example, `function greet(text)` defines a function. It does not run the function. The function runs only when code calls it with `greet(...)`.

Lua also uses **tables** to store collections of values. A table can behave like an array or a collection of named fields. In the sound-effects section, for example, we will use a table to associate names such as `paddle_hit` with sound objects.

### 2.2 LÖVE2D provides the game framework

Lua tells the game what to do, but it does not by itself provide the complete set of game services needed here. We also need a way to create a window, draw graphics, read keyboard input, and play audio.

That is the role of **LÖVE2D**. It is a free, open-source, portable framework whose runtime is implemented in C++ and whose game code is written in Lua. It provides modules for tasks such as graphics, keyboard input, audio, and math, and its API is designed to be readable and approachable.

The distinction is straightforward:

| Tool | Main responsibility |
| --- | --- |
| Lua | Describes the game's data, rules, and behavior. |
| LÖVE2D | Provides the runtime and APIs for windows, graphics, input, audio, and other game services. |

A LÖVE2D project starts from a file named `main.lua`. This file is the entry point that initializes the project and defines the callbacks LÖVE2D can call while the game runs.

LÖVE2D is not limited to small experiments. The lecture uses *Balatro* as an example of a complete game built with LÖVE2D. The framework is suitable for learning, but it can also be used for full games.

### 2.3 Set up a project

First, install the LÖVE2D application for your operating system. LÖVE2D includes the Lua runtime needed by the framework, so you do not need to install a separate Lua runtime just to run a LÖVE2D project.

A simple project can eventually contain files such as:

```text
pong/
├── main.lua
├── push.lua
├── class.lua
├── Paddle.lua
├── Ball.lua
├── font.ttf
└── sounds/
    ├── paddle_hit.wav
    ├── wall_hit.wav
    └── score.wav
```

The exact files depend on which parts of the tutorial you implement. `main.lua` is required. `push.lua` is used for virtual-resolution handling, `class.lua` provides the class helper used in the object-oriented examples, and the font and sound files are assets loaded by the game.

The examples use two small libraries:

- **push**: a library for rendering a virtual resolution inside a window. The source project is available at [Ulydev/push](https://github.com/Ulydev/push).
- **class**: a small class helper from the HUMP library. The implementation used in the examples is available at [vrld/hump/class.lua](https://github.com/vrld/hump/blob/master/class.lua).

You can run a project by dragging its folder onto the LÖVE2D executable. The lecture also mentions the VS Code extension **Love 2D Support** by Pixelbyte Studios, which provides a convenient run command.

## 3. The Game Loop: How a Game Keeps Running

A game is not a program that draws one picture and then stops. It must repeatedly check what the player is doing, change the game world, and show the updated result. This repeated process is called the **game loop**.

A useful beginner model has three stages:

1. **Input:** Find out what the player is doing, such as pressing a key.
2. **Update:** Change the game's data in response. A paddle may move, the ball may travel, or the game may switch to another state.
3. **Render:** Draw the current state so the player can see the result.

The cycle looks like this:

```text
Read input  ->  Update game state  ->  Draw the frame
     ^                                      |
     |______________________________________|
```

Think of a game as a flipbook. Each frame is one page. A single frame may show the ball at one position; the next frame shows it slightly farther along. When the frames appear quickly, the separate images look like continuous motion.

A **sprite** is an image that the game draws to the screen and can move or otherwise manipulate. Pong uses simple shapes to keep the example small, but many 2D games use sprites for characters, objects, and backgrounds.

More advanced game loops may perform multiple update steps between rendered frames. This can be useful when a game needs smaller, more consistent steps for physics calculations. For a beginner, however, input, update, and render are the essential stages to understand first.

The number of frames produced in a second is the **frame rate**, measured in frames per second (FPS). A game may run at different frame rates on different computers. The game should therefore not assume that every frame takes exactly the same amount of time. We will solve that movement problem with delta time later.

### 3.1 LÖVE2D manages the loop through callbacks

LÖVE2D runs the main loop for us. Instead of writing our own endless loop, we define functions with names that LÖVE2D recognizes. LÖVE2D calls those functions at the appropriate time. These functions are called **callbacks**.

The most important callbacks for this tutorial are:

| Callback | When LÖVE2D calls it | Typical responsibility |
| --- | --- | --- |
| `love.load()` | Once when the game starts | Initialize the window, objects, fonts, sounds, and other resources. |
| `love.update(dt)` | During each update cycle | Read continuous input and update object positions and game logic. |
| `love.draw()` | Whenever a frame is drawn | Render the current game state. |
| `love.keypressed(key)` | When a key is pressed | Handle one-time key actions, such as starting the game or quitting. |
| `love.resize(w, h)` | When the window is resized | Notify the virtual-resolution library of the new window size. |

Here is a minimal example:

```lua
function love.load()
    -- Set up the game here.
end

function love.update(dt)
    -- Update positions and game rules here.
end

function love.draw()
    -- Draw the current game state here.
end
```

`love.load` is called once, so it is a natural place for initialization. `love.update` and `love.draw` are called repeatedly while the game runs. We will gradually add game behavior to those callbacks.

### 3.2 One-time key presses and held keys are different

There are two common kinds of keyboard behavior:

- A key may trigger an action once when it is pressed. For example, pressing Enter should move the game from the start screen to the serve screen.
- A key may need to remain active while the player holds it. For example, holding W should keep moving a paddle upward.

Use `love.keypressed(key)` for the first kind. It receives the name of the key that was pressed and is triggered by the press event.

```lua
function love.keypressed(key)
    if key == 'escape' then
        love.event.quit()
    end
end
```

Use `love.keyboard.isDown(key)` when you need to check whether a key is currently being held. We will use it for paddle movement inside `love.update(dt)`.

This distinction matters: `love.keypressed` is not a continuous movement function. Holding a key does not make the callback fire repeatedly as a movement loop. Polling with `love.keyboard.isDown` lets the game check the held-key state during updates.

## 4. Understanding LÖVE2D's 2D Coordinate System

To draw or move something, the game needs a way to describe where it is. In a 2D game, a position is usually represented by an `(x, y)` coordinate pair.

LÖVE2D uses the top-left corner of the screen as the origin:

- `(0, 0)` is the top-left corner.
- Positive `x` moves to the right; negative `x` moves to the left.
- Positive `y` moves down; negative `y` moves up.

This is different from the coordinate system often used in mathematics, where positive y points upward. It is important to learn the convention used by the framework rather than assume that every coordinate system works the same way.

In a 2D game, these coordinates map to positions on the screen. When we draw a rectangle, the coordinates tell LÖVE2D where its top-left corner should appear.

### 4.1 Create the game window

Use `love.window.setMode` to set the window's width, height, and options:

```lua
WINDOW_WIDTH = 1280
WINDOW_HEIGHT = 720

function love.load()
    love.window.setMode(WINDOW_WIDTH, WINDOW_HEIGHT, {
        fullscreen = false,
        resizable = true,
        vsync = true
    })
end
```

The third argument is a Lua table of options. Its entries are key-value pairs, so their order does not matter.

The options used here mean:

- `fullscreen = false`: start in a window rather than full-screen mode.
- `resizable = true`: allow the user to resize the window.
- `vsync = true`: synchronize rendering with the display's refresh cycle to help avoid screen tearing. Screen tearing occurs when the display shows parts of different frames at the same time.

At this point, the game can use the actual window's dimensions as its coordinate space. However, that is not always the best choice for a retro-style game.

## 5. Virtual Resolution and Pixel-Art Filtering

Pong was designed for a much smaller visual space than a modern 1080p or 4K display. If we build the game directly at a high resolution, the shapes and text may not have the compact, pixelated appearance associated with classic games.

A common solution is to separate the game's **logical drawing resolution** from the **actual window resolution**.

For this example, we use:

```lua
WINDOW_WIDTH = 1280
WINDOW_HEIGHT = 720

VIRTUAL_WIDTH = 432
VIRTUAL_HEIGHT = 243
```

The window is still 1280 by 720, but the game behaves as though it is drawing on a smaller 432-by-243 canvas. The smaller coordinate space makes it easier to create a consistent retro-style layout. The `push` library handles displaying that virtual canvas inside the actual window.

### 5.1 Why the filtering mode matters

When a small image or canvas is enlarged, the graphics system has to decide how to calculate the larger image's pixels.

Two filtering approaches are useful to distinguish:

- **Bilinear filtering** blends neighboring pixels. This can make an enlarged image look smoother, but it can also make pixel art and small fonts look blurry.
- **Trilinear filtering** is another smooth filtering approach used by graphics libraries. Like bilinear filtering, it is not the choice we want for preserving crisp pixel-art edges in this example.
- **Nearest-neighbor filtering**, also called **point filtering**, selects the nearest source pixel. It preserves hard pixel edges and produces a crisp, blocky appearance.

Neither approach is universally better. Smooth filtering can be appropriate for some art styles. For a deliberately pixelated Pong presentation, nearest-neighbor filtering is the intended choice.

LÖVE2D can apply nearest-neighbor filtering by default:

```lua
love.graphics.setDefaultFilter('nearest', 'nearest')
```

### 5.2 Configure the virtual screen

Load the `push` library and configure it during initialization:

```lua
push = require 'push'

WINDOW_WIDTH = 1280
WINDOW_HEIGHT = 720
VIRTUAL_WIDTH = 432
VIRTUAL_HEIGHT = 243

function love.load()
    love.graphics.setDefaultFilter('nearest', 'nearest')

    love.window.setMode(WINDOW_WIDTH, WINDOW_HEIGHT, {
        resizable = true,
        fullscreen = false,
        vsync = true
    })

    push.setupScreen(VIRTUAL_WIDTH, VIRTUAL_HEIGHT, {
        upscale = 'normal'
    })
end
```

When drawing, call `push.start()` before drawing to the virtual canvas and `push.finish()` when virtual-resolution drawing is complete:

```lua
function love.draw()
    push.start()

    love.graphics.printf(
        'Hello Pong!',
        0,
        VIRTUAL_HEIGHT / 2 - 6,
        VIRTUAL_WIDTH,
        'center'
    )

    push.finish()
end
```

Inside the `push.start()` and `push.finish()` pair, draw using `VIRTUAL_WIDTH` and `VIRTUAL_HEIGHT`, not the actual window dimensions. The same rule applies to layout calculations and object positions. Otherwise, some elements may be positioned using one coordinate space while the rest of the game uses another.

This distinction is the main purpose of virtual resolution: the game can use a small, consistent coordinate system while still filling a much larger window.

## 6. Drawing the Pong Scene

Pong does not need complex artwork to communicate what is happening. We can represent the paddles and the ball with rectangles and use text for the title and score.

### 6.1 Draw rectangles

LÖVE2D provides `love.graphics.rectangle`:

```lua
love.graphics.rectangle(mode, x, y, width, height)
```

The first argument controls how the rectangle is drawn:

- `'fill'` draws a filled rectangle.
- `'line'` draws only its outline. This is also useful for showing debug boundaries, such as collision boxes.

For example:

```lua
-- A paddle at (10, 30), 5 pixels wide and 20 pixels tall.
love.graphics.rectangle('fill', 10, 30, 5, 20)

-- A small square ball near the center.
love.graphics.rectangle(
    'fill',
    VIRTUAL_WIDTH / 2 - 2,
    VIRTUAL_HEIGHT / 2 - 2,
    4,
    4
)
```

Remember that the position refers to the rectangle's **top-left corner**, not its center. This affects how we calculate positions near the right and bottom edges.

For example, suppose a paddle is 5 pixels wide and should leave a 10-pixel gap from the right edge. Its x-coordinate should be:

```lua
local paddleX = VIRTUAL_WIDTH - 10 - 5
```

The calculation subtracts both the desired margin and the paddle's width. If we subtract only the margin, the paddle's right edge will extend beyond the intended position.

### 6.2 Set the background color

Use `love.graphics.clear` to set the background color:

```lua
love.graphics.clear(40 / 255, 45 / 255, 52 / 255, 255 / 255)
```

The function receives red, green, blue, and alpha values. In this form, each channel is a floating-point value from `0` to `1`. Color examples are often written using values from `0` to `255`, so divide each channel by `255` to convert it to the range expected here.

To change the color used for subsequent drawing operations, call `love.graphics.setColor` with RGBA values. For example, setting the color before drawing a rectangle changes that rectangle's color.

### 6.3 Draw text and use a custom font

A game's appearance is not determined by its shapes alone. The font should fit the visual style of the game. A pixel-style game can feel inconsistent when its text uses a font that looks very different from the rest of the art.

Create a font with `love.graphics.newFont`, then make it the active font with `love.graphics.setFont`:

```lua
function love.load()
    smallFont = love.graphics.newFont('font.ttf', 8)
    love.graphics.setFont(smallFont)
end
```

You can create several font objects at different sizes and switch between them as needed.

Use `love.graphics.printf` to draw aligned text. For example, the earlier `Hello Pong!` example uses the full virtual width and the `'center'` alignment option to center the text horizontally.

At this stage, the game is visible, but it is still only a static picture. The next step is to make the objects move.

## 7. Movement: Velocity and Delta Time

A paddle should move when a player holds a key, and the ball should travel across the screen. To implement either behavior, we need to change an object's position over time.

### 7.1 Position and velocity

An object's **position** describes where it is. Its **velocity** describes how quickly and in which direction its position changes.

For a simple 2D object, we can keep track of:

- `x` and `y`: its position.
- `dx`: its horizontal velocity.
- `dy`: its vertical velocity.

In this tutorial, velocity is treated as a change in position per second. A positive horizontal velocity moves an object to the right; a negative horizontal velocity moves it to the left. With LÖVE2D's coordinate system, a positive vertical velocity moves it down, and a negative vertical velocity moves it up.

### 7.2 Why multiplying by `dt` is necessary

Imagine moving a paddle by 3 pixels every frame. On a computer running at 60 FPS, it would move 180 pixels in one second. On a computer running at 144 FPS, the same code would move it 432 pixels in one second.

The movement would depend on how many frames the computer produces. That is not what we want. A paddle should move at roughly the same speed on different computers.

LÖVE2D solves this by passing `dt` (delta time) to `love.update(dt)`. **Delta time is the number of seconds that have passed since the previous update.** It is usually a small fraction of a second.

Instead of adding a fixed amount per frame, add velocity multiplied by delta time:

```lua
position = position + velocity * dt
```

Suppose an object moves at 200 pixels per second. At 60 FPS, each update accounts for about one-sixtieth of a second, so the object moves about 200 / 60 pixels in that update. At a higher frame rate, each update moves it a smaller distance, but there are more updates in the same second. The total movement remains approximately the same.

This is why delta time is essential for frame-rate-independent movement.

### 7.3 Move a paddle while a key is held

Use `love.keyboard.isDown` to check a held key. Multiply the paddle speed by `dt` so the movement is based on elapsed time:

```lua
PADDLE_SPEED = 200

function love.update(dt)
    if love.keyboard.isDown('w') then
        player1Y = player1Y - PADDLE_SPEED * dt
    elseif love.keyboard.isDown('s') then
        player1Y = player1Y + PADDLE_SPEED * dt
    end
end
```

The first player uses W and S. The second player can use the up and down arrow keys in the same way:

```lua
if love.keyboard.isDown('up') then
    player2Y = player2Y - PADDLE_SPEED * dt
elseif love.keyboard.isDown('down') then
    player2Y = player2Y + PADDLE_SPEED * dt
end
```

### 7.4 Keep the paddle inside the screen

Without a boundary check, the paddle can move beyond the top or bottom of the play area. We can prevent this by **clamping** its y-coordinate to a valid range.

If a paddle is 20 pixels tall, its top-left y-coordinate must remain between `0` and `VIRTUAL_HEIGHT - 20`:

```lua
-- Moving upward: do not allow y to become smaller than 0.
player1Y = math.max(0, player1Y - PADDLE_SPEED * dt)

-- Moving downward: do not allow the paddle to pass the bottom edge.
player1Y = math.min(
    VIRTUAL_HEIGHT - 20,
    player1Y + PADDLE_SPEED * dt
)
```

`math.max(a, b)` returns the larger value. It prevents the y-coordinate from going below `0`. `math.min(a, b)` returns the smaller value. It prevents the paddle's top edge from moving below the lowest valid position.

When the paddle is represented as an object, use its height instead of repeating the number `20`:

```lua
self.y = math.max(0, self.y + self.dy * dt)
self.y = math.min(
    VIRTUAL_HEIGHT - self.height,
    self.y + self.dy * dt
)
```

The second form is easier to reuse because it continues to work if the paddle's height changes.

### 7.5 Give the ball horizontal and vertical velocity

Unlike a paddle, the ball can travel in both directions. We therefore track both `dx` and `dy`.

The example chooses an initial horizontal direction at random and gives the ball a small random vertical component:

```lua
math.randomseed(os.time())

ballX = VIRTUAL_WIDTH / 2 - 2
ballY = VIRTUAL_HEIGHT / 2 - 2

ballDX = math.random(2) == 1 and 100 or -100
ballDY = math.random(-50, 50)
```

`math.random(2)` returns either `1` or `2`. The expression `condition and firstValue or secondValue` is a compact Lua idiom for choosing between two values. Here, it gives the ball a horizontal velocity of either `100` or `-100`.

`math.random(-50, 50)` chooses a vertical velocity in the range from `-50` to `50`. That means the ball can start by moving slightly upward or downward. Calling `math.randomseed(os.time())` initializes the random-number generator using the current time, so repeated runs do not always begin with the same sequence of random values.

The ball's position can then be updated using the same delta-time rule:

```lua
ball.x = ball.x + ball.dx * dt
ball.y = ball.y + ball.dy * dt
```

The key idea is consistent: velocity describes movement per second, and `dt` converts that rate into the distance to move during the current update.

## 8. Organizing Game Entities with Object-Oriented Programming

So far, it is possible to store every value in a separate variable:

```lua
player1X = 10
player1Y = 30
player1Width = 5
player1Height = 20

player2X = 417
player2Y = 100
player2Width = 5
player2Height = 20
```

This works for two paddles. But imagine a game with dozens of enemies, projectiles, or other entities. Each object would need its own position, dimensions, velocity, and behavior. Managing all of those separate variables would quickly become difficult.

**Object-oriented programming (OOP)** gives us a way to group related data and behavior together.

- A **class** is a blueprint that describes what kind of object can be created.
- An **object** is an instance of that class. It has its own data and can use the methods defined by the class.
- A **field** is a value stored on an object, such as its x-coordinate or width.
- A **method** is a function associated with an object, such as a function that updates or draws it.

For Pong, a `Paddle` object can store its own position, dimensions, and vertical velocity. It can also provide methods to update and render itself. The two paddles can share the same class while keeping different field values.

### 8.1 Load the class helper and game classes

Lua does not use the same built-in class syntax as some other languages. The example uses a small helper library named `class`:

```lua
Class = require 'class'
require 'Paddle'
require 'Ball'
```

`require 'Paddle'` tells Lua to load the `Paddle.lua` module. The `.lua` extension is not written in the `require` call.

Load the class helper before loading the game classes, because the classes use the `Class` value provided by that helper.

### 8.2 Define a `Paddle` class

Here is a simplified version of the `Paddle` class:

```lua
Paddle = Class{}

function Paddle:init(x, y, width, height)
    self.x = x
    self.y = y
    self.width = width
    self.height = height
    self.dy = 0
end

function Paddle:update(dt)
    if self.dy < 0 then
        self.y = math.max(0, self.y + self.dy * dt)
    else
        self.y = math.min(
            VIRTUAL_HEIGHT - self.height,
            self.y + self.dy * dt
        )
    end
end

function Paddle:render()
    love.graphics.rectangle(
        'fill',
        self.x,
        self.y,
        self.width,
        self.height
    )
end
```

The `init` method initializes a newly created paddle. It receives the starting position and dimensions, then stores them in fields on `self`.

`self` refers to the particular object whose method is running. When player 1 calls `player1:update(dt)`, `self` refers to player 1. When player 2 calls `player2:update(dt)`, `self` refers to player 2. The method code is shared, but each object works with its own fields.

The `init` method acts as the constructor in this class helper. It runs when a new object is created and gives that object its initial values.

### 8.3 Create separate objects from the same class

Once the class is defined, create two paddle objects and one ball object:

```lua
player1 = Paddle(10, 30, 5, 20)
player2 = Paddle(VIRTUAL_WIDTH - 15, VIRTUAL_HEIGHT - 30, 5, 20)

ball = Ball(
    VIRTUAL_WIDTH / 2 - 2,
    VIRTUAL_HEIGHT / 2 - 2,
    4,
    4
)
```

The two paddles are instances of the same class. They have the same kinds of fields and methods, but they do not share the same position values. Moving player 1 does not change player 2's y-coordinate.

### 8.4 Understand Lua's colon syntax

Lua's colon syntax is important when defining and calling methods:

```lua
function Paddle:update(dt)
    -- update this paddle
end

player1:update(dt)
```

The colon automatically passes the object as the first argument. Conceptually, the call:

```lua
player1:update(dt)
```

is equivalent to:

```lua
player1.update(player1, dt)
```

Likewise, a method definition using:

```lua
function Paddle:update(dt)
```

is shorthand for a function whose first parameter is `self`:

```lua
function Paddle.update(self, dt)
```

This is why the method can refer to `self.x`, `self.y`, and the other fields belonging to the object.

### 8.5 Feed player input into the paddle objects

The `Paddle:update(dt)` method uses `self.dy` to decide how the paddle moves. The main update callback is responsible for setting that velocity based on the keys currently being held:

```lua
PADDLE_SPEED = 200

function love.update(dt)
    -- Reset the velocity before checking the keys.
    player1.dy = 0
    if love.keyboard.isDown('w') then
        player1.dy = -PADDLE_SPEED
    elseif love.keyboard.isDown('s') then
        player1.dy = PADDLE_SPEED
    end

    player2.dy = 0
    if love.keyboard.isDown('up') then
        player2.dy = -PADDLE_SPEED
    elseif love.keyboard.isDown('down') then
        player2.dy = PADDLE_SPEED
    end

    player1:update(dt)
    player2:update(dt)

    if gameState == 'play' then
        ball:update(dt)
    end
end
```

Setting each paddle's velocity to zero first is important. When no movement key is held, the paddle should stop rather than keep using the velocity from the previous update. The object then applies that velocity to its position and clamps the result to the play area.

### 8.6 Give the ball its own class methods

The ball can be organized in the same way as a paddle. It stores its position, dimensions, and velocity, and provides methods for resetting, updating, and rendering itself:

```lua
Ball = Class{}

function Ball:init(x, y, width, height)
    self.x = x
    self.y = y
    self.width = width
    self.height = height
    self.dx = 0
    self.dy = 0
end

function Ball:reset()
    self.x = VIRTUAL_WIDTH / 2 - self.width / 2
    self.y = VIRTUAL_HEIGHT / 2 - self.height / 2
    self.dx = math.random(2) == 1 and 100 or -100
    self.dy = math.random(-50, 50)
end

function Ball:update(dt)
    self.x = self.x + self.dx * dt
    self.y = self.y + self.dy * dt
end

function Ball:render()
    love.graphics.rectangle(
        'fill',
        self.x,
        self.y,
        self.width,
        self.height
    )
end
```

The `reset` method puts the ball back in the center and assigns initial velocity values. That behavior belongs on the ball because resetting its position and movement is part of managing the ball itself. Elsewhere in the game, we can simply call `ball:reset()` without repeating the coordinate calculations.

Later, when we add the `serve` state, the game can replace the random horizontal direction with one based on `servingPlayer`. The ball class still owns its data and methods; the game state determines which velocity is appropriate for that particular serve.

### 8.7 Keep the main callbacks focused

Once the behavior lives inside the objects, `main.lua` no longer needs to contain every detail of paddle movement or rendering. It can ask each object to do its work:

```lua
function love.update(dt)
    -- Set each paddle's dy from keyboard input here.
    player1:update(dt)
    player2:update(dt)

    if gameState == 'play' then
        ball:update(dt)
    end
end

function love.draw()
    push.start()

    player1:render()
    player2:render()
    ball:render()

    push.finish()
end
```

This is easier to read than a long list of unrelated variables and calculations. It also gives each class a clear responsibility: the paddle manages paddle data and behavior, the ball manages ball data and behavior, and `main.lua` coordinates the game.

## 9. Collision Detection: Knowing When Objects Touch

Movement makes the game active, but movement alone does not create interaction. The ball must bounce when it reaches a paddle or a wall. It must also trigger a score when it passes a paddle and leaves the play area.

To do that, the game needs **collision detection**: a way to determine whether two objects overlap.

### 9.1 AABB collision detection

For Pong, we can represent both the ball and each paddle as rectangles. This lets us use **AABB**, which stands for **Axis-Aligned Bounding Box**.

An axis-aligned rectangle is not rotated. Its edges remain parallel to the horizontal and vertical axes. AABB collision detection checks whether two such rectangles overlap.

A useful way to understand the test is to look for a gap. Two rectangles do not collide if one is completely to the left or right of the other, or completely above or below the other. If none of those separating conditions is true, the rectangles overlap.

For a ball and a paddle, the test can be written as:

```lua
function Ball:collides(paddle)
    -- A horizontal gap means there is no collision.
    if self.x > paddle.x + paddle.width
        or paddle.x > self.x + self.width then
        return false
    end

    -- A vertical gap also means there is no collision.
    if self.y > paddle.y + paddle.height
        or paddle.y > self.y + self.height then
        return false
    end

    -- No separating gap was found, so the rectangles overlap.
    return true
end
```

The function checks two axes:

1. **Horizontal separation:** Is one rectangle entirely to the left of the other?
2. **Vertical separation:** Is one rectangle entirely above the other?

If either answer is yes, the rectangles do not overlap and the function returns `false`. If neither axis has a separating gap, the function returns `true`.

This approach is simple and effective for Pong because its paddles and ball are represented by axis-aligned rectangles. It is not a general solution for every possible shape or rotated object, but it is enough for this game.

### 9.2 Collision detection and collision response are separate jobs

Finding an overlap is only the first part. The game must also decide what to do about it. This second part is called **collision response**.

When the ball hits a paddle, the example:

1. Reverses the horizontal velocity so the ball travels away from the paddle.
2. Increases the horizontal speed slightly to make later rallies more challenging.
3. Moves the ball just outside the paddle so it is no longer overlapping.
4. Changes the vertical velocity while keeping its current up-or-down direction.

For example, when the ball hits the left paddle:

```lua
if ball:collides(player1) then
    -- Reverse horizontal direction and increase its speed slightly.
    ball.dx = -ball.dx * 1.03

    -- Place the ball just to the right of the left paddle.
    ball.x = player1.x + player1.width

    -- Keep the current vertical direction, but vary its speed.
    if ball.dy < 0 then
        ball.dy = -math.random(10, 150)
    else
        ball.dy = math.random(10, 150)
    end
end
```

The factor `1.03` increases the magnitude of the horizontal velocity by three percent on each paddle hit. This gradually makes the game faster.

The repositioning step is especially important. The ball may move several pixels during one update and end up partially inside the paddle. If we reverse its direction but leave it inside the paddle, the next update may detect another collision immediately. That can cause repeated or unwanted collision responses. Moving the ball just outside the paddle prevents it from remaining embedded in the rectangle.

The right paddle uses the mirrored response: reverse the horizontal velocity and place the ball just to the left of that paddle. The exact x-coordinate depends on the ball's width and the paddle's position.

### 9.3 Bounce the ball off the top and bottom edges

The top and bottom of the screen are simpler than paddle collisions. We do not need to compare two rectangles; we only need to compare the ball's position with the screen boundaries.

When the ball reaches the top, set its y-coordinate to `0` and reverse its vertical velocity. When it reaches the bottom, place it at the lowest valid y-coordinate and reverse the vertical velocity again:

```lua
-- Top edge.
if ball.y <= 0 then
    ball.y = 0
    ball.dy = -ball.dy
end

-- Bottom edge. The subtraction accounts for the ball's height.
if ball.y >= VIRTUAL_HEIGHT - ball.height then
    ball.y = VIRTUAL_HEIGHT - ball.height
    ball.dy = -ball.dy
end
```

The sign change makes the ball move in the opposite vertical direction. Resetting its position to the boundary also prevents it from continuing beyond the visible play area.

Notice the difference between a wall bounce and a missed paddle:

- The top and bottom edges reverse the ball's vertical direction.
- A paddle collision reverses its horizontal direction.
- Passing the left or right edge is not a bounce. It means a player has missed, so the game should award a point.

## 10. Scores and Game States

The ball can now move and bounce, but the game still needs a way to keep score and decide what should happen before, during, and after a rally.

A **game state** describes the current phase of the game. In this Pong example, a single string variable is enough to represent the phase:

```lua
gameState = 'start'
```

The game uses four states:

| State | Meaning |
| --- | --- |
| `start` | The opening screen. The ball is stationary, and the game waits for the player to continue. |
| `serve` | The ball is positioned for a serve, and the game identifies who will serve. |
| `play` | The ball moves, collisions are processed, and a rally is active. |
| `done` | A player has reached the winning score, so the game displays the result. |

This is a simple form of a **state machine**. A state machine describes a system in terms of states and the transitions that move it from one state to another.

The reason to use states is that the same input or object should not always have the same effect. Pressing Enter on the opening screen should begin the serve sequence. Pressing Enter during a serve should begin the rally. Pressing Enter after the game ends should restart the match. The current state tells the game which action is appropriate.

### 10.1 Award a point when the ball leaves the screen

If the ball passes the left edge, player 2 scores. If it passes the right edge, player 1 scores.

The example also makes the player who was scored against serve next. This means the ball will travel toward the opponent at the start of the next rally.

```lua
if ball.x < 0 then
    servingPlayer = 1
    player2Score = player2Score + 1

    if player2Score == 10 then
        winningPlayer = 2
        gameState = 'done'
    else
        gameState = 'serve'
        ball:reset()
    end
end

if ball.x > VIRTUAL_WIDTH then
    servingPlayer = 2
    player1Score = player1Score + 1

    if player1Score == 10 then
        winningPlayer = 1
        gameState = 'done'
    else
        gameState = 'serve'
        ball:reset()
    end
end
```

The sequence is important:

1. Determine which side the ball has passed.
2. Increase the other player's score.
3. Check whether that score reaches 10.
4. If the winning score has been reached, record the winner and enter the `done` state.
5. Otherwise, enter the `serve` state and reset the ball for the next rally.

The `ball:reset()` method is responsible for returning the ball to its starting position. In the serve phase, the game then assigns the ball's launch velocity.

### 10.2 Choose the serve direction

The ball should travel toward the opponent of the player who is serving. Since the left player is player 1 and the right player is player 2:

- If player 1 serves, the ball moves to the right, so `dx` is positive.
- If player 2 serves, the ball moves to the left, so `dx` is negative.

The vertical velocity can be randomized so that the ball does not always follow exactly the same path:

```lua
if gameState == 'serve' then
    ball.dy = math.random(-50, 50)

    if servingPlayer == 1 then
        ball.dx = math.random(140, 200)
    else
        ball.dx = -math.random(140, 200)
    end
end
```

The serving player's identity therefore controls the sign of the horizontal velocity, while the random values add some variation to the serve.

### 10.3 Use input to move between states

Press Enter to move through the opening, serve, and finished phases:

```lua
function love.keypressed(key)
    if key == 'escape' then
        love.event.quit()

    elseif key == 'enter' or key == 'return' then
        if gameState == 'start' then
            gameState = 'serve'

        elseif gameState == 'serve' then
            gameState = 'play'

        elseif gameState == 'done' then
            gameState = 'serve'
            ball:reset()

            player1Score = 0
            player2Score = 0

            -- The player who did not win serves first in the new match.
            if winningPlayer == 1 then
                servingPlayer = 2
            else
                servingPlayer = 1
            end
        end
    end
end
```

This code demonstrates how the same key can have different meanings depending on the current state. It also resets the score when a new match begins and gives the first serve to the player who did not win the previous match.

### 10.4 Update and draw according to the current state

The state should control both behavior and presentation.

For example, the ball should move only while the game is in the `play` state. The paddles may still be allowed to move in other states; that is a design choice. The example allows paddle movement at any time, while the ball's movement is restricted to active play.

The drawing code can also display different text for each state:

- In `start`, show a welcome message and instructions to press Enter.
- In `serve`, show which player is serving and ask the players to press Enter.
- In `play`, keep the screen focused on the rally and score.
- In `done`, show the winning player and a restart instruction.

Thinking in states prevents the game from becoming a collection of unrelated conditions scattered through the code. It gives each phase a clear purpose and makes the transitions easier to follow.

## 11. Sound Effects: Giving Events Feedback

A game can be playable without sound, but it may feel less responsive and less complete. Sound effects give the player another way to recognize what has happened.

For Pong, we can use different sounds for different events:

- A paddle hit can use a bright, short sound.
- A top- or bottom-wall bounce can use a softer or duller sound.
- A score can use a stronger sound that signals a mistake or a lost point.

The important idea is that sound should communicate the meaning of an event. It is not merely background decoration.

### 11.1 Load sound files

LÖVE2D provides `love.audio.newSource` for loading audio. Store the sources in a Lua table so they can be accessed by name:

```lua
sounds = {
    ['paddle_hit'] = love.audio.newSource(
        'sounds/paddle_hit.wav', 'static'
    ),
    ['score'] = love.audio.newSource(
        'sounds/score.wav', 'static'
    ),
    ['wall_hit'] = love.audio.newSource(
        'sounds/wall_hit.wav', 'static'
    )
}
```

The second argument controls how the audio is loaded:

- Use `'static'` for small sound effects that can be loaded into memory immediately.
- Use `'stream'` for larger audio, such as music, which can be streamed over time.

The table uses string keys so that code can request a sound by its meaning rather than by remembering its position in a list. Bracket notation, such as `sounds['paddle_hit']`, works with string keys. For simple alphanumeric keys, Lua also allows a shorter form such as `sounds.paddle_hit`; bracket notation remains useful when a key contains characters that cannot be used in a field name.

### 11.2 Play a sound when an event happens

A sound source has a `play` method. Call it when the corresponding event occurs:

```lua
if ball:collides(player1) then
    ball.dx = -ball.dx * 1.03
    ball.x = player1.x + player1.width

    sounds['paddle_hit']:play()
end
```

The colon syntax appears again because `play` is a method on the sound object. The same idea applies to wall collisions and scoring: play `wall_hit` when the ball bounces from the top or bottom, and play `score` when the ball leaves the left or right side.

You can create simple retro sound effects with browser-based tools such as **Bfxr** and **ChipTone**. The most important design step is to make sure each sound supports the meaning of the event it represents.

## 12. Handle Window Resizing

Because the project uses a virtual canvas, the `push` library needs to know when the actual window changes size. LÖVE2D provides the `love.resize` callback for this purpose.

```lua
function love.resize(w, h)
    push.resize(w, h)
end
```

The callback receives the new window width and height. Passing those values to `push.resize` allows the library to adjust the virtual canvas to the resized window.

This callback is relevant when the window is created with `resizable = true`. Without notifying `push`, the virtual-resolution layout may not be synchronized with the new window dimensions.

## 13. Putting the Pieces Together

A useful way to understand the architecture is to look at each part's responsibility:

| Part | Responsibility |
| --- | --- |
| `main.lua` | Initializes the game and coordinates the callbacks, objects, and states. |
| `Paddle.lua` | Stores a paddle's data and defines its update and render behavior. |
| `Ball.lua` | Stores the ball's data and defines its movement, reset, rendering, and collision test. |
| `push.lua` | Provides the virtual-resolution drawing setup. |
| `class.lua` | Provides the class helper used to define game objects. |
| `sounds/` | Contains the audio files loaded by the game. |
| `font.ttf` | Contains the custom font used for the retro-style text. |

The framework callbacks remain the outer structure of the game:

```lua
function love.load()
    -- Configure the window and virtual resolution.
    -- Load fonts and sounds.
    -- Create paddles and the ball.
    -- Initialize scores and the starting game state.
end

function love.update(dt)
    -- Read held-key input.
    -- Update paddles.
    -- Update the ball only while gameState == 'play'.
    -- Check collisions and scoring.
    -- Apply state transitions when needed.
end

function love.draw()
    -- Begin virtual-resolution drawing.
    -- Draw the background, paddles, ball, score, and state message.
    -- Finish virtual-resolution drawing.
end

function love.keypressed(key)
    -- Handle one-time actions such as Enter and Escape.
end

function love.resize(w, h)
    -- Forward the new window size to push.
end
```

This is an architectural outline, not a complete drop-in game file. The earlier sections provide the individual code patterns and explain what belongs in each part. Keeping the callbacks focused while moving entity-specific behavior into classes makes the project easier to extend.

## 14. A Practical Build Order

If you are implementing Pong for the first time, build it in small steps. Each step gives you something visible to test before you add another system.

1. **Create the LÖVE2D project.** Add `main.lua` and confirm that the framework opens a window.
2. **Draw a simple scene.** Add a background, two paddles, a ball, and a title.
3. **Set up the virtual resolution.** Add `push`, use nearest-neighbor filtering, and move all layout calculations to virtual coordinates.
4. **Add keyboard input.** Use `love.keypressed` for one-time actions and `love.keyboard.isDown` for held movement.
5. **Add delta-time movement.** Move the paddles and ball using velocity multiplied by `dt`.
6. **Clamp the paddles.** Keep them inside the top and bottom boundaries.
7. **Organize the entities.** Move paddle and ball data and behavior into their own classes.
8. **Add collision detection and response.** Detect paddle overlap, reverse the ball's direction, and move it out of the paddle. Add top- and bottom-wall bounces.
9. **Add scoring and game states.** Implement `start`, `serve`, `play`, and `done` transitions.
10. **Add sound and resizing.** Play sounds for important events and notify `push` when the window changes size.

Testing after each step makes it easier to identify the source of a problem. For example, if the paddles move too quickly, inspect the velocity and `dt` calculation before changing the collision code.

## 15. Key Ideas to Remember

Pong is small, but it demonstrates a reusable structure for 2D games:

- **The game loop** repeatedly processes input, updates the world, and renders the result.
- **The coordinate system** gives every object a position in the game world.
- **Virtual resolution** separates the game's logical layout from the actual window size.
- **Drawing functions** turn the current game data into visible shapes and text.
- **Velocity and delta time** make movement depend on elapsed time rather than the number of frames.
- **Classes and objects** keep each entity's data and behavior together.
- **Collision detection** identifies interactions, while **collision response** determines what happens next.
- **Game states** organize the phases of play and determine which actions are valid.
- **Sound effects** give important events immediate feedback.

The most important mental model is that the game world is represented by data, the update step changes that data, and the draw step makes the current data visible. Once that relationship is clear, more complex games become easier to reason about: they may contain more objects and more rules, but they still rely on the same basic ideas.
