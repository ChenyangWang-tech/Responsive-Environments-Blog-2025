# Week 4

### Labs

In this tutorial, the instructor began by demonstrating how to create a new empty scene in Unity.  A basic layout was established using simple geometry, such as a cube and a plane to serve as the floor.  The instructor then explained how to create and apply a material to the ground surface by selecting a suitable texture from the asset folder and assigning it to the Mesh Renderer component of the plane, giving the ground a more realistic look.

![5d1105fced4fb3a536d646784bff8f5](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/77cb4b42-0429-481a-9b4a-058d3bcb304d)

Subsequently, the teacher introduced the import of 3D models from three different asset websites. They are respectively sketchfab, turbosquid, assetstore.unity. After I replaced the model with a heart, I downloaded the file and, following the teacher's instructions, carefully mapped the textures to the appropriate slots to enhance the visual details of the model.

![679bd98bd400a32bde405ea2c39f83a](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/b425dc76-5d82-419f-bba9-a1490aa4ad0e)

![c4709c6d0e792e9a9ac73bf5ff2deaf](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/d39e0ff0-4a69-4e8c-8c61-a3a1cae33d6a)

Created a simple C# script. Click Model - Add component - rename - Double-click the code - Write the code

![7b726d35c5cc7e20e9390edc08f1cea](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/619519b1-7d0a-4a1d-82b6-5b08102a3798)

![884b10af2906d8f125100bc3bd4d71b](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/5e3fe292-b630-4716-872b-a1f9071af944)

![9387ebf5625854c445b9bf82706a1a9](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/26210889-cb47-4c33-82e3-dc9b3e4e68a7)

### Project Development

This week, the progress of our project is as follows:
1. This week, we completed the initial construction of the main scene. The game background is set in the icy and snowy Arctic region. Natural elements such as snow, pine trees, rocks, the ocean and water surfaces are arranged in the environment, and the overall artistic style is low-poly.
2. We also added characters (such as Capsule and C1), a camera system, background music, and a SerialReaderObject for serial communication to prepare for subsequent interaction with Arduino hardware.

###  Game Development Steps:

#### Step 1: Create a New Unity Project and Set Up the Basic Structure

Start by creating a new Unity 3D project and set up the main scene (SampleScene). Add a Main Camera, a Directional Light, and the basic UI structure to ensure the project is well-organized.

![d78ce0be724e9a6ab0fa06333aa1a56](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/61bee95a-ef75-4d4f-b9ea-c585b3d5862c)

#### Step 2: Build the Scene Environment

Add terrain elements such as snowy plains, mountains, forests, and an ocean surface (OceanPlane). Use low-poly style models like pine trees, rocks, plants, and ice blocks to create an arctic-themed atmosphere.

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/2fe2b566fde5661ba9229a4984a9cbcdd8396ed7/image/week5-sprint1-03.png)

#### Step 3: Import and Configure Character Objects

Add main character models (such as Capsule and C1) to the scene and organize them in the Hierarchy panel with proper naming. Configure objects needed for player control (e.g., Player and StartPoint).

![8cf4556323447897eac4009945ebc15](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/d984e4e9-f068-4c87-bdae-48ac38ff3fea)

#### Step 4: Add Serial Communication Functionality

Create the SerialReader.cs script and attach it to a new empty GameObject named SerialReaderObject. Set the serial port path to enable communication with external hardware like Arduino.

#### Step 5: Set Up Environmental Elements and Audio

Add background music (BackgroundMusic) and a UI Canvas to the scene to display game information or prompts, enhancing immersion.

![30816a214c3cb8e0a1e8afb774dbfa8](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/92aebe41-4015-407b-ac65-babd1f2e2bc5)

#### Step 6: Expand and Refine Scene Details

Continue adding underground areas, obstacles, and path guides. Duplicate and rename multiple objects to construct the level structure, enriching the environment’s complexity and depth.

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/2fe2b566fde5661ba9229a4984a9cbcdd8396ed7/image/week5-sprint1-01.png)

#### Step 7: Run and Debug the Game

Run the scene frequently by clicking Unity’s Play button to test object interactions, camera angles, and whether data is successfully read from the serial port and printed to the Console.

![e1b2262c9c36798b8781ef01a573d34](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/a0850099-58b5-44fd-85c8-067f63609926)

---

### Reading & Reflections
This piece really stood out to me. The idea of sound as a material for games—not just as background—reveals a dimension often overlooked in interface design and creative tools. Dolphin describes sound toys as “units of interaction,” functioning much like buttons or sliders in visual interfaces. They’re event triggers, but ones that are more intuitive, more embodied.

It got me thinking: What if we used sound—rather than visuals—as the core feedback mechanism for system states? How would that reshape our approach to UI? Imagine a dashboard where data states are communicated through shifting frequencies, or a creative tool where you compose music by physically manipulating particles of sound. In this framework, sound is no longer just the output—it becomes part of the system’s structure.

Kanaga's speech can be described as a "hallucinogen of design". He said, "Music is an object, a living being, and a game mechanism," which is almost a challenge to our logical thinking. His way of thinking is not like constructing a system, but more like "modulating existence". As a practitioner of creative technology, this actually offers a completely different development path: instead of determining a rule and then applying it to the material, let the material grow on its own, and the design merely "listens" and "guides".

This is the speech that has touched me the most. As a creative person in designing interfaces, sounds and Spaces, Arnott's "perceptual deceleration design" concept is a gentle criticism of our kind of "show-off design". What he said was: Design should not fill up attention but leave blank Spaces for it.

---

### Peer Support

This week we conducted experiments based on the discussions in the previous weeks, and many unexpected problems also occurred. In the process of trying to make Unity obtain Arduino data, for the same code file, my teammate's Windows version of Unity can smoothly obtain Arduino data, but my Mac version of Unity always displays "Serial port data acquisition timeout" or "Serial port data acquisition failure" in the console. After asking the teacher and trying other methods, in order not to delay the progress of the project, I still chose to use the Windows version of Unity. In addition to realizing serial port data, during this week's experiment, I also realized the control and movement of the main object by the camera in Unity.

---
