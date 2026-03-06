# Week 7

### Labs
This week, the progress of our project is as follows:
1. This week, we established the core concept of our project based on the Taoist philosophy "Dao produces One, One produces Two, Two produces Three, and Three produces all things," and created a mind map to clarify the visual and logical structure.

2. In terms of implementation, we used TouchDesigner in combination with Leap Motion gesture recognition to create two interactive demos, each showcasing the dynamic evolution of particles expanding from the center to the generation of all things.
   
---
##### Concept Development

First, we brainstormed around key concepts of Taoism and created a spider diagram to visualize our ideas.

![image](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/cb4f35ec-a495-460d-87b1-267eccf06237)

"In this project, we conducted some foundational research this week, expanding our imagination based on the existing natural philosophy of "Taoism" and created a mind map. Through discussions, we developed a phased presentation by controlling the evolutionary rhythm of a particle system, demonstrating: ""The Tao" begets "One"" (monochromatic particles diffusing from the center), ""One" begets "Two"" (splitting into "Yin" and "Yang" particles), ""Two" begets "Three"" (generating a third type of particle), and ""Three" begets "All Things"" (the particle swarm proliferating explosively).

Implementation in TouchDesigner:

- Scene 1: ""The Tao" begets "One"" - "One" emerges from the "Void"
We aim to visualize ""The Tao" begets "One"" by generating a particle system within a sphere, representing the undifferentiated primordial state before the division of "Yin" and "Yang". By adjusting parameters such as particle velocity, direction, size, and lifespan, we create interactions where particles attract, repel, merge, or diffuse, forming dynamic relationships within the system.

- Scene 2: ""One" begets "Two"" - The duality and interaction of "Yin" and "Yang"
We will gradually differentiate the unified particles into two opposing polarities, "Yin" and "Yang". By controlling particle movement direction, a cyclical flow is established between the two poles.

- Scene 3: ""Two" begets "Three"" - "Yin" and "Yang" complement each other to generate new forms
Three particle types: In the particle system, we add a third dimension of particles. When particles come into contact, they may merge to form a new particle group, or split from existing particles to create new ones. The particles move around a central point in space, forming spiral or wave-like patterns, symbolizing the blending of "Heaven's Qi" and "Earth's Qi" to produce new vitality.

- Scene 4: ""Three" begets "All Things"" - "All Things" emerge from the interplay of three forces
Particle propagation: At this stage, we enable particles to "grow" or "divide" into more particles, forming rich patterns and groups that symbolize the birth of "All Things". By making particles continuously expand outward from the origin, we gradually generate more complex graphics and structures. Through setting attraction and repulsion forces between particles, the particle groups interact in various ways to form dynamic changes resembling "life". We will experiment with incorporating natural elements like "wind" and "gravitational fields" to simulate the "unceasing generation" found in nature."



##### leapmotion gesture interaction

- We began testing Leap Motion for gesture-based interaction. Following the official documentation, I downloaded UltraLeap and started integrating it into the project. Leap Motion provides us with an intuitive way to express dynamic changes.
  
![fa5129f9c71d9c6ccf960aeb3541de8](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/2fce3f05-7e55-4ae9-b9f1-7225618609f0)

![70be777fc443cd19253dc67135333fd](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/036ca6e1-ab94-4c01-b33e-0d7f877a44a6)

![image](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/924ccdc1-2deb-417e-84fb-9860a457a0f9)

- Detecting different gestures and using math operations to translate those into parameter changes.
  
![image](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/7f9cd19e-a676-4926-94f2-192bc2faed75)

##### Making demo1
As a starting point, I created a demo based on Taoist philosophy, which emphasizes the unity of opposites. I aimed to express a liquid-like visual that reflects the ongoing transformation between Yin and Yang. Therefore, I developed a real-time generative interactive visual interface.
The concept of “Dao” is interpreted as a constant state of fusion and transformation. At the core of this project is a liquid-flowing sphere, visually enhanced with a surrounding particle system and controlled via hand gestures.

- Core Visual Elements: The central white flowing shape is a sphere deformed using noise, twist, and instancing, creating the effect of dynamic liquid motion. Nodes like sphere, noise, and twist (SOPs – Surface Operators) were used for shaping. Surrounding particle effects were achieved through multiple light and geo nodes for illumination and instancing.
- Real-Time Interaction: Gesture recognition (e.g., via Kinect or Leap Motion) controls the position of the sphere. In the network, nodes like cam, info, and topto might capture camera or sensor data. The Translate parameter of geo3 is dynamically driven by expressions such as op('geo2').par.scale + 0.005, which responds to gesture or input data for live position or scale adjustments.
- Visual Rendering: A render node compiles and displays all 3D objects on screen. Phong material nodes enhance lighting effects on surfaces. Texture processing and color mapping are handled using lookup, color, and other TOPs (Texture Operators).
- Parameter Animation & Particle System: The particle system is likely controlled via instance, lookup, noise, and a custom ramp or texture for particle distribution and coloring. Dynamic expressions in the Uniform Scale settings drive continuous transformation of the visuals.
  
![image](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/88f2e3d4-bbec-4c07-8ae9-87b2d1aa974f)

![image](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/d9317868-1c9b-487d-bd21-1bb618618d6f)


https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/9e35a6a3-24c6-402c-9f28-4553972189fe

- Teaching video：https://www.bilibili.com/video/BV1EG4y1g72Z/?spm_id_from=333.1387.favlist.content.click&vd_source=6e99a6bb7d56d76cfcc2b5e23c24ed0d



##### Making demo2
This particle-based visual combines Leap Motion (UltraLeap) gesture recognition. At the center of the screen, a large number of GPU-accelerated particles burst outward into branch-like structures, with a real-time hand tracking window in the lower-left corner, driving the visual response.

- This work is intended to visually represent a Taoist philosophy of continuous generation (“生生不息”):
Initially, the particles converge at the center like primordial energy (before the separation of Heaven and Earth).
The appearance of a hand (representing intention, or “Yi”) triggers symmetry-breaking, symbolizing Yin-Yang interaction.
From this, diverse structures emerge — resembling trees, neurons, or galaxies — embodying the Daoist principle from the Tao Te Ching:
“Man follows the Dao, and Dao follows nature.”

![image](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/85e72aca-2df2-4d6b-8c3e-f7ec686be948)

![image](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/8b7af7dc-2d52-4fa1-bba0-52f05f1e0e92)

https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/aad1b718-ffa1-456c-931f-beadfa7796ca

- Teaching video：
https://www.youtube.com/watch?v=e2FtkufeErY


---

### Peer Support

fill in with your own summary of what you discussed

---

### Project Development
