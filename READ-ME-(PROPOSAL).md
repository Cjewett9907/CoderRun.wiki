## CoderRun - Themed infinte runner

### Background and Overview

CoderRun is a themed infinite runner combining the challenge of a runner and visual effects of the THREE.js library.

The concept of an infinite runner is there is a constantly updating state which the user must interact with in time in order to survive as long as possible.

The state is initiated as an empty space with a brief introduction to the story or the game.  The is then slowly populated with increasing frequency, difficulty, and variability of challenges. 

### Functionality & MVP  

In CoderRun, users will be able to:

- [ ] Create a character
- [ ] Hear sounds (with optional mute button)
- [ ] Start and pause the game


In addition, this project will include:

- [ ] An About box describing the basic functionality
- [ ] A start page (with options)

### Wireframes

This app will consist of a single screen with the game canvas and nav links to the Github, my LinkedIn, and the About and Details boxes.  

Sound controls along the top will include Play and Mute buttons.

upon clicking a key the game will pause and the sound options, and return to mainscreen options populated.


### Architecture and Technologies

This project will be implemented with the following technologies:

- Vanilla JavaScript for overall interaction,
- `HTML5 Canvas` for DOM manipulation and rendering,
- THREE.JS Javascript library for objects, sprites, animations, lighting, and collision detection.
  (JUSTIFICATION: I'm generating an infinite runner game with multiple sprites, animations, lighting, and collision based logic that would greatly benefit from the THREE.js library. This would help me generate a more flashy and recruiter impressing Javascript project).

- `Web Audio API` for sound generation, processing and control. `WebAudioAPI` allows for simultaneous sounds with more dependable time triggering

- Webpack to bundle and serve up the various scripts.

In addition to the webpack entry file, there will be four scripts involved in this project:

`screen.js`: this script will handle the logic for creating and updating the necessary DOM elements.

`objects.js`: this script will house the physics logic for the asteroids.

`audio.js`: this script will handle the audio logic and the creation of `AudioEvent`s based on the input parameters outlined above. The programming paradigm will be an audio graph consisting of buffers and processing nodes, all connected into a master bus, and referencing a global AudioContext with its own timeline.
 

### Implementation Timeline

**Day 1**: Learn THREE.js and JS OOP.
- [] Completed basic THREE.js tutorial
- [] Started basic run lane logic
- [] Completed WebAudioAPI Tutorial and loaded basic sound from static assets

**Day 2**: Setup basic infinite runner logic.  Goals for the day:

- [] Finished momentum collision physics on my version of the CoderRun project
- [] completed basic run lane logic
- [] Get `webpack` serving files and frame out index.html

**Over the weekend**: Goals for the days:

- [] Learn enough `Web Audio` to render an object to the `Canvas` element and create a sound
- [] Complete the `object.js` module (constructor, update functions)
- [] Get sounds to play on collisions
- [] Build first sound library
- [] Get collision graphics working
- [] handle Collision logic to gameover functionality



**Day 3**: Logic heavy day, Goal for the day:

- [] Export an `AudioEvent` object with correct type and handling logic
- [] Have a functional screen on the `Canvas` frontend that correctly handles creation and running of the simulation.
- [] Make sure that starting, stopping, and resetting works.


**Day 4**: Create the logic backend. Build out modular functions for handling the different evolutions. Goals for the day:

- [] Debug controls
- [] Debug logic
- [] Update style



**Day 5**: Install the controls for the user to interact with the game. Style the frontend, making it polished and professional. Goals for the day:

- [] Test the project for bugs
- [] Deploy the project on GitHub Pages

### Bonus features

There are many directions in which this project could evolve.

- [ ] Add attacks that remove objects
- [ ] Add special movements
- [ ] Add levels
