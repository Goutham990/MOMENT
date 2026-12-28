# MOMENT

**An interactive 3D study of light, time, and atmosphere.**

MOMENT is a self-contained interactive 3D web experience built with Three.js, custom GLSL shaders, and GSAP transitions. Set in Kharagpur, India, it explores how a single place transforms through the changing light of a full day.

The experience defaults to **Kharagpur, India**, on **December 29, 2026**. Its sun position is driven by an illustrative NOAA-style solar approximation, rather than a precision astronomical or weather-data service.

## Experience the full day

Move through 24 hours and watch the environment respond continuously:

- Sun position and solar altitude
- Shadows and their direction
- Horizon and atmospheric colors
- Reflections across the infinity pool
- Warm interior lighting as daylight fades

### Time controls

- **Circular time dial** — drag the sun handle around the dial to change the time of day.
- **Bottom scrubber** — move through the day with a continuous timeline.
- **Compare** — drag a split-screen divider to compare two times of day side by side.
- **Replay** — watch a 12-second sweep from dawn to night.
- **Data** — inspect the solar altitude curve and the lighting calculations.
- **Fullscreen** — press `F` to enter a more contemplative fullscreen view.

## Visual and rendering features

MOMENT combines a real-time 3D scene with custom shader-driven atmosphere and lighting:

- **Atmospheric scattering sky** — shader-based sky color and atmospheric response.
- **Moving fBM clouds** — animated fractal Brownian motion cloud formations.
- **Twinkling starfield** — stars emerge and animate as the scene transitions into night.
- **Reflective infinity pool** — water reflections respond to the changing environment.
- **Dynamic daylight** — shadows, horizon colors, and scene illumination evolve with the sun.
- **Warm interior lighting** — artificial lighting becomes prominent as daylight fades.
- **GSAP transitions** — smooth transitions between time states and experience modes.

## Technology

- [Three.js](https://threejs.org/) — 3D scene and rendering
- GLSL — custom atmospheric, cloud, starfield, and water shaders
- [GSAP](https://gsap.com/) — animation and interface transitions
- NOAA-style solar approximation — illustrative sun-position calculation

## Getting started

MOMENT is designed as a self-contained browser experience.

```bash
git clone https://github.com/Goutham990/MOMENT.git
cd MOMENT
```

Open the project's standalone entry file in a modern browser, or use the development setup and scripts provided in the repository if it includes a build configuration.

For the intended visual experience, use a modern browser with WebGL support and a device capable of smoothly rendering real-time 3D graphics.

## Solar model note

The default date and location provide a reference scenario for exploring the visual passage of time. The solar calculation is an **illustrative NOAA-style approximation** used to drive the scene's lighting. It should not be treated as a certified ephemeris, a source of precise solar-position data, or a substitute for operational daylight calculations.

## Project

- **Repository:** [Goutham990/MOMENT](https://github.com/Goutham990/MOMENT)

## License

Refer to the repository for the project's current license and usage permissions.
