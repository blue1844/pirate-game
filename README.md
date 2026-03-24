# Pirate Ship Navigator - Web Game Assignment

A Phaser-based pirate ship sailing game where you navigate your vessel, collect treasure, battle enemies, defeat bosses, and use power-ups strategically.

## How to Play

1. **Open `index.html`** in any modern web browser
2. **Controls:**
   - WASD - Move your ship
   - Arrow Keys - Aim the cannon
   - SPACEBAR - Fire cannons (hold to charge for stronger, faster shots)
   
3. **Game Mechanics:**
   - **Collect Treasure** (⭐) - +10 points each
   - **Destroy Enemies** (🔴) - +25 points each
   - **Defeat Boss** (🔴 large) - +100 points, +2 levels
   - **Avoid Enemy Contact** - Lose 10 health
   - **Collect Power-ups** (colored squares):
     - 💚 **Health** (green) - Restore 30 HP
     - 🔥 **Rapid Fire** (orange) - 3-second automatic rapid fire
   - **Level Up** - Automatically at 50 points (increases enemy count)
   - **Game Over** - When health reaches 0

## New Features

✨ **Power-Up System**
- Health restore (green squares)
- Rapid fire mode (orange squares) - holds down for 3 seconds
- Power-ups spawn randomly during gameplay

✨ **Boss Fights**
- Boss spawns at higher levels (level 5+ or score 200+)
- Large red circle with unique behavior
- Boss fires projectiles at player
- Boss has 100 HP and takes charged shots better
- Defeating boss gives 100 points + 2 bonus levels
- Use charged shots to defeat faster

✨ **Improved Shooting System**
- **Spread Shooting** - Fire 3 bullets in a spread pattern
- **Charge System** - Hold SPACE to charge up shots:
  - Increases shot speed (up to +200 speed)
  - Increases shot size (visual feedback)
  - Deals more damage to enemies
  - Extra damage bonus (50 points) for destroying enemies with full charge
- **Rapid Fire Mode** - Active power-up auto-fires 3-bullet spreads continuously

## Features

✅ Player-controlled ship with rotation and movement  
✅ Treasure collection mechanic  
✅ Multiple AI enemy types and behavior  
✅ Boss enemy with unique pattern  
✅ Three-bullet spread cannon system  
✅ Charge mechanics for powerful shots  
✅ Power-up collection system  
✅ Dynamic difficulty scaling  
✅ Collision detection & physics  
✅ Responsive UI with real-time stats  
✅ World boundaries (ship bounces off edges)  

## Game Mechanics

### Shooting & Aiming
- **Aiming**: Use Arrow Keys (↑↓←→) to rotate and aim your cannon
  - Left/Right arrows = rotate continuously
  - Up arrow = point up, Down arrow = point down
- **Normal Shot**: Press and release SPACE quickly → 3-bullet spread at high speed
- **Charged Shot**: Hold SPACE to charge up (1-2 seconds) → Larger, faster bullets with even more speed and damage
- **Rapid Fire**: Collect orange power-up → Auto-fires every frame for 3 seconds
- **Projectile Range**: Bullets travel 3x farther than before - you can shoot from a safe distance!

### Enemies
- Small red circles that chase the player
- Deal 10 damage on contact
- Can be destroyed with any cannon fire

### Boss
- Large red circle that appears at higher levels
- Slower than regular enemies
- Fires projectiles at player (15 damage)
- Requires multiple hits to defeat (100 HP)
- Charged shots deal 5% more damage per charge level

## Game Rules

- Score = Treasure + Enemies + Bosses destroyed
- Health starts at 100
- Each enemy collision deals 10 damage
- Each boss collision deals 15 damage
- Each treasure = +10 points
- Each enemy = +25 points
- Each boss = +100 points + 2 levels
- Game levels up every 50 points
- Higher levels = more enemies spawn
- Boss spawns at level 5+ or score 200+

## File Structure

```
vibe coding game/
├── index.html      (Main HTML file - open this in browser)
├── game.js         (Phaser game logic - 500+ lines)
└── README.md       (This file)
```

## Requirements

- Modern web browser (Chrome, Firefox, Safari, Edge)
- No installation needed
- Uses Phaser 3 from CDN

## How to Submit

1. Ensure both `index.html` and `game.js` are in the same folder
2. Test by opening `index.html` in a browser
3. Test all features: movement, shooting (normal & charged), power-ups, enemies, boss
4. Submit the entire folder to your assignment system

## Advanced Game Mechanics

### Charge System Explained
- Hold SPACE and watch charge build to 100
- Release to fire - stronger charge = faster + bigger projectile
- Charged shots restore stamina faster and deal bonus damage
- Visual feedback via UI charging bar

### Difficulty Scaling
- Base enemy count: 3
- Enemy count increases by 1 per level
- Boss spawns when conditions met (high level + high score)
- Enemies spawn from edges of screen

### Collision System
- Arcade physics for movement
- Overlap detection for power-ups, treasure, bosses
- Collider physics for enemies bouncing off world edges

## Customization Ideas (Extra Credit?)

Want to extend further? Try adding:
- Different enemy formations/waves
- More power-up types (speed boost, invincibility)
- Boss phases (different behavior at different HP)
- Sound effects & background music
- Particle effects for explosions
- Multiple lives system
- Leaderboard/high scores
- Different weapon types (laser, missiles)
