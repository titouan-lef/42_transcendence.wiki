
This describes how data travels through the game loop, from the start of a match to its conclusion.
Communication is done through messages, each tagged with a status field from the Status enum in the file `data_transfert.ts`.
```
enum Status {
	START,			// game begins
	STOP,			// game finished
	TIMING,			// countdowns
	RENDER,			// deltaT -> slow motions
	GOAL,			// score
	OPTIONS,		// precise game options
	POSITIONS,		// positions of ball and players
	OBJECT,			// tornados / meteors / thunders
	EVENT			// particules launcher
}
```

## 1. Game Initialization

When a new game starts, the server sends:
- START → basic player info
- OPTIONS → game configuration (map, ball, wind, etc.)
- POSITIONS → initial placement of ball and players
```
new game → START → OPTIONS → POSITIONS
```

## 2. Countdown Phase (TIMING)

Before each round begins, a countdown occurs:
- TIMING messages loop until the round starts.
```
TIMING → TIMING → TIMING → TIMING
 (3)      (2)      (1)      (Go!)
```
After countdown → move to active gameplay.

## 3. Active Gameplay Loop

During a round, several message types can be sent repeatedly:
- POSITIONS → ball & players movement
- OBJECT → optional hazards (tornado, meteor, lightning)
- EVENT → particle effects (collision, impulse, explosion)

These updates loop until a goal event happens.

## 4. Goal Sequence

When a goal is detected:
- RENDER → slow-motion effect
- GOAL → updated score
- EVENT → goal explosion or pause particles
- OPTIONS (optional) → refreshed configuration if the game mode allows dynamic parameters
- RENDER → return to normal speed

Return to TIMING for the next round countdown
```
GOAL → EVENT → (OPTIONS?) → RENDER → TIMING
```

## 5. End of the Game

When the match is finished:
- STOP is sent once to cleanly terminate gameplay and confirm final state.
```
end game → STOP
```

## 6. Dashboard Request (Client → Server)

Independently from in-game messages, the client may request the HTTPS Dashboard for stats or match info.