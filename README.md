# Neon Heist

A top-down open-world driving game in a single HTML file. No build, no dependencies.

## Play

Open `index.html` in any browser, or play online via GitHub Pages:
https://ayaan5775.github.io/neon-heist/

## Controls

- **WASD / Arrow keys** — drive and steer
- **Space** — handbrake
- **Shift** — NOS boost (short burst, recharges)
- **Touch** — on-screen stick (left) + BRAKE / NOS buttons (right)

## Objective

Grab 5 loot bags from the glowing drop points scattered on the roads, then reach the pink
safehouse before the 60-second timer runs out. Traffic is live — every collision costs
speed and 1.5 seconds. Bags are worth 100 points each, and every second left on the clock
at the safehouse is worth 25 more.

## What's inside

- Arcade car physics (acceleration, drift, handbrake, NOS)
- A 6x6 city grid with solid buildings and neon road markings
- 26 traffic cars on looping routes
- Canvas renderer with camera follow, screen shake, particles and scanline styling
- Keyboard and mobile touch controls, responsive to any screen size
