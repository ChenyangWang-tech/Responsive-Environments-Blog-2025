# Sprint 2 Documentation

**Project Title -Three gives birth to all things** 
---

### Team members: 

- 23014809 Jinjing Zhou
- 24001444 Chenyang Wang

---

### Overview & Project Description

This project explores Taoist philosophy through interactive generative visuals, specifically interpreting the concept: "Dao produces One, One produces Two, Two produces Three, and Three produces all things." Using TouchDesigner and gesture recognition (Leap Motion/MediaPipe), we created a dynamic particle system that evolves through four stages, each representing a phase of cosmic generation. The system responds to hand gestures, allowing users to influence the transformation between states visually and sonically.

---

### Key themes:

- Primordial Unity ("Dao → One"): Particles emerge from a void-like center.
- Duality ("One → Two"): Particles split into opposing forces (Yin/Yang).
- Harmony ("Two → Three"): Interaction generates a third element.
- Diversity ("Three → All Things"): Explosive proliferation into complex structures.

---

### Overview & Project Description

This project is based on the philosophical concepts of the ancient Chinese classic, _the Dao De Jing_. The phrase, “The Dao gives birth to One, One gives birth to Two, Two gives birth to Three, and Three gives birth to all things,” comes from Chapter 42 of _the Dao De Jing_ and describes the process of cosmic creation. It embodies Daoist cosmology and evolutionary thought. By integrating this concept with the procedural generation capabilities of TouchDesigner, the project explores the dynamic evolution from the Dao to all things.

Through the combination of visuals, interactivity, and algorithms, we attempt to transform this Eastern cosmological perspective into a perceptible digital experience. The entire process progresses from the initial state of the Dao, to the emergence of duality, then to the integration of multiple forces, ultimately culminating in the birth of all things. The rhythmic transformations of particles resonate with Daoist philosophy, illustrating the transition from nothingness to existence, and from singularity to multiplicity. This not only conveys the idea of natural harmony but also expresses the infinite transformations of the universe.

(A detailed explanation of this theory can be viewed and browsed through the official website of this theory https://www.daodejing.org/42.html)

---

### Components Used:  

- Software: TouchDesigner, Python (for MediaPipe integration)
- Hardware: Leap Motion (early prototype), webcam (for MediaPipe)
- Libraries: UltraLeap SDK, MediaPipe Hands

### Images:  

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/bf37891d7c27e636e72702711bec14f89628b4cc/image/week10-sprint2-component%20used.png)

---

## Process

### Step 1

First, we discussed the theme wanted to express with my teammates. My teammates listed four themes, all of which seemed interesting. After the final comparison, we decided to do the theme of _Three Lives and All Things_.

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/ce490e1e81bd71b2d4887db535d029a67bfd7036/image/week10-sprint2-step%201-3.png)

(Image from https://www.pnas.org/doi/10.1073/pnas.2102267118 )

### Step 2

Based on the first step, we visualize the theme through sketches.

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/d359942858a8f69f72bc9ead19ce1cdd087210be/image/week10-sprint2-sketch.jpg)

### Step 3 -- Scene 1: ""The Tao" begets "One"" - "One" emerges from the "Void"
- Design: A noise-deformed sphere with fluid dynamics, representing the "uncarved block" of Taoism.
- Nodes: sphere (SOP) + noise (TOP) + instancing for particle emission.
- Interaction: Palm-open gesture triggers particle emission from the center.

https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/assets/1317/58b3b385-981f-489f-9d75-4d0bdffb5a5b

### Step 4 -- Scene 2: ""One" begets "Two"" - The duality and interaction of "Yin" and "Yang"

- In the center of the screen is a dynamic pattern composed of numerous particle trails, exhibiting complex spiral and vortex structures. The visuals feature dense white trails, generating continuous evolution and intricate pattern changes, creating a strong sense of flow and chaos.
- Additional modules and controls
  
https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/assets/1317/06b74cfe-3819-45af-a521-006ca72b6254

### Step 5 -- Scene 4: ""Three" begets "All Things"" - "All Things" emerge from the interplay of three forces

- Design: Teal particle waves forming organic branching structures.
- Nodes: feedback (TOP) + particle (CHOP) with curl noise for organic motion.
- Interaction: Finger spread accelerates particle division.

https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/assets/1317/1ae681cc-66bf-4d3e-b5fa-09367732bf41

### Step 6 -- Part 4 Visual Effects Production

https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/assets/1317/e8851cae-a8d0-4fda-a488-8baf869ca749

### Step 7 -- Media pipe Section

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/68001c7fe64733bb2da8681c85ba9eebc9c4b211/image/week10-sprint2-Media%20pipe%20part.png)

---

## Video Demonstration

https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/assets/1317/96f050c1-216d-451c-ae15-e23e10d64db9

---

### screen recording

https://www.dropbox.com/scl/fi/hcf6j3ve42h6jpq7daprs/week10-sprint2-record-screen-Trim.mp4?rlkey=3qeaocfhirudcakfb4nmj39ap&st=8qd4z0bt&dl=0

---

## Final Images

### Part 1

#### Scene 1: ""The Tao" begets "One"" - "One" emerges from the "Void"
We aim to visualize ""The Tao" begets "One"" by generating a particle system within a sphere, representing the undifferentiated primordial state before the division of "Yin" and "Yang". By adjusting parameters such as particle velocity, direction, size, and lifespan, we create interactions where particles attract, repel, merge, or diffuse, forming dynamic relationships within the system.

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/4ffaa0853aae172f8c3fb0fa3376a19f3e89008b/image/week10-sprint2-%E9%81%93%E7%94%9F%E4%B8%80.png)

### Part 2

#### Scene 2: ""One" begets "Two"" - The duality and interaction of "Yin" and "Yang"
We will gradually differentiate the unified particles into two opposing polarities, "Yin" and "Yang". By controlling particle movement direction, a cyclical flow is established between the two poles

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/3bf387638abf857faf41be54da3440c62aa2a5d4/image/week10-sprint2-%E4%B8%80%E7%94%9F%E4%BA%8C.png)

### Part 3

#### Scene 3: ""Two" begets "Three"" - "Yin" and "Yang" complement each other to generate new forms
Three particle types: In the particle system, we add a third dimension of particles. When particles come into contact, they may merge to form a new particle group, or split from existing particles to create new ones. The particles move around a central point in space, forming spiral or wave-like patterns, symbolizing the blending of "Heaven's Qi" and "Earth's Qi" to produce new vitality.

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/f09d7276967ade7055c22c54c721bd04fb749a7e/image/week10-sprint2-%E4%BA%8C%E7%94%9F%E4%B8%89.png)

### Part 4

#### Scene 4: ""Three" begets "All Things"" - "All Things" emerge from the interplay of three forces
Particle propagation: At this stage, we enable particles to "grow" or "divide" into more particles, forming rich patterns and groups that symbolize the birth of "All Things". By making particles continuously expand outward from the origin, we gradually generate more complex graphics and structures. Through setting attraction and repulsion forces between particles, the particle groups interact in various ways to form dynamic changes resembling "life". We will experiment with incorporating natural elements like "wind" and "gravitational fields" to simulate the "unceasing generation" found in nature."

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/c7959f5ce8716a8f0525e2c248f24330a8eac4e9/image/week10-sprint2-%E4%B8%89%E7%94%9F%E4%B8%87%E7%89%A9.png)

---

### Link to TouchDesigner Files

https://www.dropbox.com/scl/fi/a5gc23jjd5gqaoydil9yu/Three-gives-birth-to-all-things.toe?rlkey=kvz1rqbxjvn9kzk2wv63hwhtq&st=7t0b1wej&dl=0

---

### Design Justification 

This project draws its conceptual foundation from Chapter 42 of the Dao De Jing, which outlines the Daoist cosmological progression: “The Dao gives birth to One, One gives birth to Two, Two gives birth to Three, and Three gives birth to all things.” This ancient philosophy informs the structural and aesthetic design of the work. By translating this metaphysical sequence into a generative visual process, we aim to embody the Daoist understanding of cosmic evolution.

TouchDesigner was chosen for its strengths in procedural generation and real-time interactivity, enabling the transformation of abstract philosophical stages into dynamic digital expressions. Each design stage—from unity to duality to multiplicity—is visually rendered through evolving particle systems and algorithmic behavior. These transformations metaphorically represent the shift from formlessness to form, and from simplicity to complexity.

The use of interactivity and rhythm in the particle systems mirrors Daoist ideas of balance, emergence, and constant flux. This design approach not only pays homage to Eastern cosmology but also invites viewers to engage with a living, evolving system—reflecting the Dao’s core principle of harmony within change.

---

### Reflection

In reflecting on this project, I’ve come to realize that although we began with genuine respect and enthusiasm for the Dao De Jing, transforming its philosophical concepts into an interactive experience turned out to be far more complex and challenging than I initially imagined. We attempted to re-present the abstract and layered idea of “Dao produces One, One produces Two, Two produces Three, and Three produces all things” through a particle system, gesture-based interaction, and visual transitions. But in certain aspects, I feel that what we’ve created hasn’t gone deep enough, nor been sensitive enough to the subtleties of what the text implies.

One of the clearest shortcomings lies in the division of the four stages. While the transitions make sense visually, the emotional rhythm and pacing feel somewhat forced. The movement from one phase to another carries a sense of deliberate “design,” lacking the unpredictability and subtle ambiguity that true generation should contain. The flow from nothingness to existence, from unity to multiplicity, in our current system feels more like a series of triggers than something that organically emerges. I believe this goes against the very spirit of spontaneity and natural unfolding that we initially hoped to embody.

Another aspect I feel uncertain about is the gesture-based control system. While it certainly introduces a layer of interactivity and, to some extent, enhances immersion, for some viewers it may not establish a genuine inner connection. Rather than feeling as though they are co-generating the universe, participants may feel more like they are simply “operating a visual tool.” This sense of detachment, I think, may stem from a lack of meaningful feedback—what exactly did my gesture change? Did I really influence the direction of the system? These questions are not always clearly answered in the experience.

Looking forward, I want to refine and deepen the project in two ways. First, I hope to soften the structural boundaries between stages by introducing “transitional blurring.” Instead of a clearly segmented four-part progression, I envision something more like ink spreading on paper—visual storytelling that bleeds and blends from one phase into the next. Let “One becomes Two” not just appear as a visible split, but as a subtle atmospheric shift toward duality. Let “Three creates all things” unfold not as a sudden explosion, but as a slow, irreversible expansion. Second, I want to strengthen the emotional resonance between the viewer and the system. In the future, I imagine using sound, light, or even faint whispers of language to create responses from the system that acknowledge human presence. Even the subtlest gesture should ripple through the particles or trigger some barely noticeable audio shift—just enough to make the viewer feel: I am here, and the system knows I am here. That sense of mutual awareness, of silent presence, is much closer to what I think it means to approach the Dao.


### Team members’ division of labor

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/f523d69bfcc762e0ccb7ffdde8b45a9c65d5e9b9/image/week10-sprint2-team.png)
