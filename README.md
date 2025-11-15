# Particle Life Simulation

A mesmerizing interactive simulation demonstrating emergent behavior through simple particle interactions. Watch as hundreds of particles create complex, organic patterns based on attraction and repulsion rules.

## What is Particle Life?

Particle Life is a simulation where different types of particles interact with each other through simple attraction and repulsion forces. Despite the simplicity of the rules, the system exhibits emergent behaviors that resemble living organisms, creating patterns that flow, orbit, cluster, and dance across the screen.

### The Science Behind It

Each particle type has a relationship with every other type (including itself), defined by a force value between -1 (strong repulsion) and +1 (strong attraction). These simple rules create complex behaviors:

- **Attraction** (positive values): Particles pull toward each other
- **Repulsion** (negative values): Particles push away from each other
- **Neutral** (near zero): Particles ignore each other

The magic happens when these forces combine with physics properties like friction and interaction range, creating emergent patterns that can look like:
- Swirling galaxies
- Flocking birds
- Chemical reactions
- Cellular organisms

## Features

- **6 Particle Types**: Each with unique colors and interaction rules
- **Real-time Physics**: 600 particles interacting simultaneously
- **Interactive Controls**: Adjust physics parameters on the fly
- **Visual Effects**: Customizable particle size and motion trails
- **Presets**: Three carefully crafted behavioral patterns
- **Performance Stats**: Live FPS and particle count display

## How to Use

1. **Open the Simulation**: Simply open `particle-life-simulation.html` in any modern web browser
2. **Watch**: Observe the particles interact and form patterns
3. **Experiment**: Use the controls to modify behavior

### Controls

#### Simulation
- **Reset Simulation**: Restart with new random particle positions
- **Randomize Rules**: Generate new random interaction rules

#### Physics Parameters
- **Friction** (0.5 - 0.99): Higher values = smoother motion, lower = more erratic
- **Force Strength** (0.1 - 3.0): Controls the intensity of attractions/repulsions
- **Interaction Range** (40 - 200): How far particles can "see" each other

#### Visual Settings
- **Particle Size** (1 - 8): Size of each particle
- **Trail Effect** (0 - 0.3): Creates motion blur effect (higher = longer trails)

#### Presets
- **Orbiting Clusters**: Particles form rotating groups
- **Chaotic Dance**: High-energy, unpredictable movements
- **Harmonious Flow**: Smooth, flowing patterns

## Experimentation Ideas

Try these combinations to discover interesting behaviors:

1. **Slow Motion Ballet**
   - Friction: 0.95
   - Force: 0.5
   - Range: 120
   - Trail: 0.2

2. **Explosive Energy**
   - Friction: 0.7
   - Force: 2.5
   - Range: 60
   - Trail: 0.05

3. **Cosmic Dance**
   - Use "Orbiting Clusters" preset
   - Friction: 0.9
   - Trail: 0.15

4. **Primordial Soup**
   - Randomize rules several times until you find interesting behavior
   - Friction: 0.85
   - Force: 1.5
   - Range: 100

## Technical Details

### Implementation
- **Pure JavaScript**: No external dependencies
- **HTML5 Canvas**: Hardware-accelerated rendering
- **Particle System**: 600 particles (6 types × 100 particles)
- **Physics Engine**: Custom force-based simulation with spatial wrapping

### Performance
- Runs at 60 FPS on modern hardware
- Optimized distance calculations
- Efficient particle updates

### Browser Compatibility
Works in all modern browsers that support:
- HTML5 Canvas
- ES6 JavaScript
- CSS3 (for styling)

## The Emergence Phenomenon

What makes this simulation fascinating is **emergence** - complex patterns arising from simple rules. No particle is programmed to create galaxies, orbits, or flowing patterns. These behaviors emerge naturally from the interaction rules.

This mirrors many natural phenomena:
- Ant colonies organizing without central control
- Birds flocking in coordinated patterns
- Molecules self-organizing into complex structures
- Market dynamics from individual trading decisions

## Tips for Discovery

- **Be Patient**: Some rule sets take time to develop interesting patterns
- **Randomize Multiple Times**: Keep clicking "Randomize Rules" until something captivating appears
- **Adjust Gradually**: Small parameter changes can have big effects
- **Watch for Patterns**: Look for clusters, orbits, waves, or explosions
- **Combine Effects**: Trail effects reveal particle paths and can highlight hidden patterns

## License

Free to use, modify, and share. Created as a creative exploration of emergent systems.

## Acknowledgments

Inspired by Jeffrey Ventrella's "Clusters" and the broader field of artificial life research.

---

**Enjoy exploring the beautiful complexity that emerges from simplicity!**
