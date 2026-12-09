# Getting Started with MotorIng

This guide walks you through building a small game with MotorIng, from an empty map to a playable scene. The full working example lives in `Demo.java`.

**Try it first:**

```bash
./build.sh demo
```

## Contents

1. [Core ideas](#1-core-ideas)
2. [Create the map](#2-create-the-map)
3. [Add physical objects](#3-add-physical-objects)
4. [Build the world and window](#4-build-the-world-and-window)
5. [Make things move with systems](#5-make-things-move-with-systems)
6. [Add player input with controllers](#6-add-player-input-with-controllers)
7. [Start the game](#7-start-the-game)
8. [Putting it all together](#8-putting-it-all-together)

---

## 1. Core ideas

| Concept | What it is |
|---|---|
| **Map** | The static part of the level (walls), loaded from a `.txt` file |
| **Physical** | Any object that lives in the world: items, enemies, the player |
| **World** | A map plus all the physicals in it |
| **System** | A modular rule that runs every update (physics, win conditions, input...) |
| **Controller** | Connects a player's input to a physical object |
| **GameLoop** | Runs the systems and redraws the world on every update |

MotorIng is modular: if your game does not need gravity, simply do not add a physics system.

## 2. Create the map

Maps are plain `.txt` files. Every `#` becomes an immovable wall.

```
##########
#        #
#        #
#        #
##########
```

Load it with `MapReader`:

```java
Map map = MapReader.read("demo/maps/map.txt");
```

> A world without borders is possible in principle, but for now every world needs a map file.

## 3. Add physical objects

Anything that moves or can be interacted with is a `Physical`. You can use `Physical` directly, or extend it (or `Interactuable`) to make your own types. `Potion` in the demo is an example.

```java
Potion potion = new Potion(5, 1);
Potion secondPotion = new Potion(2, 4);
Physical character = new Physical(2, 1, 'o');
```

The constructor takes the starting position (`x`, `y`) and, for a plain `Physical`, the character used to draw it.

Then store all of them, **including the player**, in a `Vector<Physical>`:

```java
Vector<Physical> physicals = new Vector<>();
physicals.add(potion);
physicals.add(secondPotion);
physicals.add(character);
```

## 4. Build the world and window

```java
World world = new World(map, physicals);

// Create and display the game window.
Draw draw = new Draw(world, (JframeInput) input);
draw.drawMap();
```

`input` is the `JframeInput` instance that the window and the controllers share (see [section 6](#6-add-player-input-with-controllers)). Create it before `Draw`.

At this point you have a working world, but nothing moves yet.

## 5. Make things move with systems

Systems are how behavior gets into the game. Create the `GameLoop` and add the systems you need:

```java
GameLoop game = new GameLoop(world, draw);
game.addSystem(physics); // e.g. the physics system used in Demo.java
```

On every update the loop runs each system and then redraws the world.

### Custom systems

For one-off rules you do not need a separate class. Create a `GameSystem` inline and override `update`. This example shows a win message once every potion has been collected:

```java
game.addSystem(new GameSystem() {
    private boolean won = false;

    @Override
    public void update(World world) {
        if (won) return;

        boolean hasPotions = false;
        for (Physical p : world.getPhysicals()) {
            if (p instanceof Potion) {
                hasPotions = true;
                break;
            }
        }

        if (!hasPotions) {
            won = true;
            draw.showMessage("You won!");
        }
    }
});
```

## 6. Add player input with controllers

Controllers are managed by a special system, the `ControllerSystem`. Create a `Vector<Controller>`, fill it with one controller per player, and register it with the game.

### Option A: `UserController` (simple)

One player, direct movement.

```java
Vector<Controller> controllers = new Vector<>();

// Keyboard input shared with the window.
Input input = new JframeInput();
UserController userInput = new UserController(character, input);

controllers.add(userInput);
game.addSystem(new ControllerSystem(controllers));
```

### Option B: `PlayerController` (flexible)

Use it when you need any of the following:

- Several players in the same scene
- Different behavior for a single press (`on`) and for holding a key (`onHeld`)
- Predefined or custom key bindings

```java
Vector<Controller> controllers = new Vector<>();

PlayerController c1 = new PlayerController(player1, input, Bindings.wasd())
        .on("UP", new PaddleMove(-1))
        .on("DOWN", new PaddleMove(1));

PlayerController c2 = new PlayerController(player2, input, Bindings.arrows())
        .onHeld("UP", new PaddleMove(-1))
        .onHeld("DOWN", new PaddleMove(1));

controllers.add(c1);
controllers.add(c2);
game.addSystem(new ControllerSystem(controllers));
```

Each `PlayerController` receives:

1. The **physical** it controls (`player1`, `player2`)
2. The **input**, the same `JframeInput` for every player
3. The **bindings**: `Bindings.wasd()` and `Bindings.arrows()` are provided by default

Then you attach actions to named inputs with `.on(...)` or `.onHeld(...)`. `PaddleMove` here is an example action from the demo.

## 7. Start the game

Call `start()` once, from exactly one place (ideally the main class):

```java
game.start();
```

## 8. Putting it all together

Order matters. This is the full sequence:

1. Create the `JframeInput`
2. Load the map with `MapReader`
3. Create the physicals and add them to a `Vector<Physical>`
4. Create the `World`
5. Create the `Draw` window
6. Create the `GameLoop`
7. Add systems (physics, custom rules)
8. Create the controllers and add the `ControllerSystem`
9. Call `game.start()`

See `Demo.java` for a complete, runnable version.