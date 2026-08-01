Here are some videos of my more interactive/visual projects if you'd like a quick look!

[Project videos](https://drive.google.com/drive/folders/1V_DQKoVeC0hWaHYEhuQJ0T3vcrqPGWji?usp=sharing)

I'm **not** a Computer Science student, and these projects are self-taught. I've built these projects independently, teaching myself the concepts and technologies through documentation, YouTube and ChatGPT. All three of the projects below were built during summer 2025, when I started exploring computer science independently and discovered how much I enjoyed it. There are other personal and university projects across my repositories too.

All projects were developed on a 2-core/4-thread laptop, making performance optimisation particularly important.

### Computer Builder

Built an interactive computer simulator in C++ and SFML, recursively constructing circuits from basic logic gates and allowing higher-level components to be composed from their underlying circuits.

- Designed a component architecture separating circuit definitions from runtime signal state, enabling circuits to be packaged, copied and saved to JSON.
- Implemented hierarchical components including an ALU with registers, multiplexers, addition and increment operations.
- Developed an MVC-style architecture to separate the circuit model from visualisation and control.
- Built a graphical interface for constructing and visualising circuits with reusable components and persistent circuit layouts.

**Technologies:** C++, SFML, CMake, JSON

### OpenGL Physics Simulation

Built a C++/OpenGL simulation of bouncing balls inside a transparent cube, with basic lighting, camera control and ImGui.

- Optimised ball-ball collision detection from O(N²) to spatial partitioning, increasing the simulation from 1,000 balls at 18 FPS to 5,000 balls at 19.6 FPS.
- Implemented GPU instancing for rendering, increasing performance to 36.8 FPS with 5,000 balls.
- Used performance profiling to identify collision and rendering bottlenecks and guide optimisation.

**Technologies:** C++, OpenGL, GLSL, ImGui, CMake

### JUCE DJ Application

Developed a beginner-friendly DJ application in C++ using JUCE, allowing users to mix individual song stems such as drums and vocals with automatic tempo matching.

- Implemented multithreaded audio processing, separating audio and UI threads and using background threads for computationally intensive tasks such as offline time-stretching.
- Integrated external audio-processing libraries including SoundTouch and RubberBand, and developed a Python preprocessing pipeline for stem separation, beat-grid generation and BPM estimation.
- Investigated real-time and offline pitch-preserving time-stretching, identifying performance and audio-quality limitations in the available implementations.

**Technologies:** C++, JUCE, Python, RubberBand, SoundTouch, multithreading
