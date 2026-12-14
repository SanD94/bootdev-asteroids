# Asteroids

A small Asteroids clone built with Python and Pygame for the [Boot.dev](https://www.boot.dev/) curriculum. Dodge incoming asteroids and shoot them to survive. Large asteroids split into two smaller ones when hit, and the smallest ones disappear. A collision with your ship ends the game.

## Run locally

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then run this command from the project directory. The project targets Python 3.13, which uv can install for you.

```sh
uv run --locked main.py
```

## Controls

| Key | Action |
| --- | --- |
| `W` | Move forward |
| `S` | Move backward |
| `A` | Turn left |
| `D` | Turn right |
| `Space` | Fire (hold to keep shooting) |

## Extending the project

These TODOs are optional ideas for making the game your own:

- [ ] Add a scoring system.
- [ ] Implement multiple lives and respawning.
- [ ] Add an explosion effect for asteroids.
- [ ] Add acceleration to player movement.
- [ ] Make objects wrap around the screen instead of disappearing off-screen.
- [ ] Add a background image.
- [ ] Create different weapon types.
- [ ] Make asteroids lumpy instead of perfectly round.
- [ ] Give the ship a triangular hitbox instead of a circular one.
- [ ] Add a shield power-up.
- [ ] Add a speed power-up.
- [ ] Add bombs the player can drop.
