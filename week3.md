# Week 3

### Labs

In this teaching video, the teacher first demonstrated how to create a new 3D project in Unity and set up the basic development environment. This gave me an understanding of the basic construction of unity.

![cc95ea88757c65eca5956afd8525a7f](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/2b712771-4aa0-40d3-a1e4-3c0089a06923)

![184331d2e046bb12b0c35992e05d4fe](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/a3f93e92-3b42-4467-9838-2f7c89745e93)


### Project Development


After analyzing Arduino components and their functions with my peer this week, we gradually determined the main interaction methods and Arduino components used in the first project. At the same time, we wanted to choose a component that can control the movement of the main object in Unity by identifying the player's movement, so that players will have a better interactive experience.

Therefore, in the process of looking for references, we found that some makers had written on github that it might be possible to use Arduino Mpu6050. So, we decided to try using this component first. At the same time, we also found a link about the introduction of this component.

#### Part 1

This week's experiment is to receive data from Arduino in Unity.

Based on the discussion in the previous two weeks and the determination of the topic, we chose the Mpu6050 component of Arduino because it can capture the acceleration and gravity of the moving object.
So first, we need to write code in the Arduino part to obtain the data of Mpu6050.

#### Arduino part

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/ac41231fcf7c5ccf8f56cecc8073d1dc65ee2621/image/week4%20arduino%20data.png)

```
#include <Wire.h>
#include <MPU6050.h>

MPU6050 mpu;

void setup() {
  Serial.begin(115200);
  Wire.begin();
  mpu.initialize();
}

void loop() {
  // Define raw sensor data variables
  int16_t ax_raw, ay_raw, az_raw, gx_raw, gy_raw, gz_raw;
  mpu.getMotion6(&ax_raw, &ay_raw, &az_raw, &gx_raw, &gy_raw, &gz_raw);
  
  //Convert raw data to actual values (units: g or °/s)
  float ax = ax_raw / 16384.0;  // Assuming accelerometer range ±2g
  float ay = ay_raw / 16384.0;
  float az = az_raw / 16384.0;
  
  float gx = gx_raw / 131.0;    // Assuming gyroscope range ±250°/s
  float gy = gy_raw / 131.0;
  float gz = gz_raw / 131.0;

  //Format data as JSON and send to the serial port
  String data = "{\"ax\": " + String(ax, 2) + ", \"ay\": " + String(ay, 2) + 
                ", \"az\": " + String(az, 2) + "}";

  Serial.println(data);  // Send data to the serial port
  delay(100);  // Delay 100ms to reduce data output frequency
}
```

#### unity part ###

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/7bb0c6b2440fd9f1879655ea5af4b2b5cf127856/image/week4%20unity%20data%20gained%20from%20arduino.png)

```
using System;
using System.IO.Ports;
using UnityEngine;

public class SerialReader : MonoBehaviour
{
    SerialPort serialPort;

    // MPU6050 data
    float ax, ay, az, gx, gy, gz;

    public Transform player; // main object
    public float moveSpeed = 5f; // control space and volocity
    public float jumpForce = 5f; // jump force

    void Start()
    {
        Debug.Log("尝试打开串口..."); // try to open the serial port

        // 设置串口名称和波特率（与 Arduino 一致） set the name of serial port and Arduino baud rate the same as Arduino
        serialPort = new SerialPort("COM4", 115200);
        serialPort.ReadTimeout = 2000; // Increase the read timeout 

        try
        {
            serialPort.Open();
            Debug.Log("串口打开成功！当前端口: " + serialPort.PortName); //Print serial port status in Unity console “Serial port opened successfully! Current port:”
        }
        catch (Exception e)
        {
            Debug.LogError("串口打开失败: " + e.Message); //Print serial port status in Unity console “Serial port opening failed:”
        }
    }

    void Update()
    {
        if (serialPort != null && serialPort.IsOpen)
        {
            try
            {
                string data = serialPort.ReadLine(); // Read a whole line of data
                Debug.Log("收到数据: " + data);  //Print serial port status in Unity console “Received data:+ data”

                // Parsing JSON data
                ParseData(data);

                // Applied Motion
                ApplyMovement();
            }
            catch (TimeoutException)
            {
                Debug.LogWarning("串口读取超时..."); //Print serial port status in Unity console “Serial port read timeout...”
            }
            catch (Exception ex)
            {
                Debug.LogError("串口读取失败：" + ex.Message); //Print serial port status in Unity console “Serial port reading failed:++ ex.Message”
            }
        }
    }

    void ParseData(string data)
    {
        try
        {
            // Parsing JSON data using JsonUtility
            MPU6050Data mpuData = JsonUtility.FromJson<MPU6050Data>(data);

            // Get the parsed data
            ax = mpuData.ax;
            ay = mpuData.ay;
            az = mpuData.az;
            gx = mpuData.gx;
            gy = mpuData.gy;
            gz = mpuData.gz;

            Debug.Log($"解析后数据 → AX: {ax}, AY: {ay}, AZ: {az}, GX: {gx}, GY: {gy}, GZ: {gz}");
        }
        catch (Exception e)
        {
            Debug.LogError("解析数据失败: " + e.Message); //Print serial port status in Unity console “Failed to parse data:“
        }
    }

    void ApplyMovement()
    {
        if (player == null)
        {
            Debug.LogWarning("Player 对象未设置！");
            return;
        }

        // Left and right movement logic (based on X-axis acceleration)
        Vector3 move = new Vector3(ax * moveSpeed, 0, 0) * Time.deltaTime; // Amplify the effect of ax
        player.Translate(move, Space.World);

        // Jump logic (based on Y-axis acceleration)
        if (ay > 1.2f && Mathf.Abs(player.GetComponent<Rigidbody>().velocity.y) < 0.1f)
        {
            player.GetComponent<Rigidbody>().AddForce(Vector3.up * jumpForce, ForceMode.Impulse);
        }

        // Print current acceleration data (can be used for debugging)
        Debug.Log($"当前加速度：AX: {ax}, AY: {ay}, AZ: {az}");
    }

    void OnApplicationQuit()
    {
        if (serialPort != null && serialPort.IsOpen)
        {
            serialPort.Close(); // Close the serial port on exit
            Debug.Log("串口已关闭"); //Print serial port status in Unity console“Serial port closed”
        }
    }

    // Define MPU6050 data structure
    [System.Serializable]
    public class MPU6050Data
    {
        public float ax;
        public float ay;
        public float az;
        public float gx;
        public float gy;
        public float gz;
    }
}
```



### Reading & Reflections
This piece really stood out to me. The idea of sound as a material for games—not just as background—reveals a dimension often overlooked in interface design and creative tools. Dolphin describes sound toys as “units of interaction,” functioning much like buttons or sliders in visual interfaces. They’re event triggers, but ones that are more intuitive, more embodied.

It got me thinking: What if we used sound—rather than visuals—as the core feedback mechanism for system states? How would that reshape our approach to UI? Imagine a dashboard where data states are communicated through shifting frequencies, or a creative tool where you compose music by physically manipulating particles of sound. In this framework, sound is no longer just the output—it becomes part of the system’s structure.

Kanaga's speech can be described as a "hallucinogen of design". He said, "Music is an object, a living being, and a game mechanism," which is almost a challenge to our logical thinking. His way of thinking is not like constructing a system, but more like "modulating existence". As a practitioner of creative technology, this actually offers a completely different development path: instead of determining a rule and then applying it to the material, let the material grow on its own, and the design merely "listens" and "guides".

This is the speech that has touched me the most. As a creative person in designing interfaces, sounds and Spaces, Arnott's "perceptual deceleration design" concept is a gentle criticism of our kind of "show-off design". What he said was: Design should not fill up attention but leave blank Spaces for it.

---

### Peer Support

This week, my teammates and I discussed the visual style of the game. First, we found some visual references of different styles, such as low-polygon style, pixel style, cartoon style and hand-painted style. I personally think that any art style plays a pivotal role in the game production process. Game interaction is important, but the art style can make players interact smoothly. Therefore, after comparing our first project, we chose the low-polygon style. Because this game uses Arduino data to control the movement and vision of the main object, too complex visual styles may visually disturb the players.

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/f1662f8c59f37021c995893d1d848624a08f13bd/image/week%204%20visual%20style.jpg)

---

### Project Development

This week we conducted experiments based on the discussions in the previous weeks, and many unexpected problems also occurred. In the process of trying to make Unity obtain Arduino data, for the same code file, my teammate's Windows version of Unity can smoothly obtain Arduino data, but my Mac version of Unity always displays "Serial port data acquisition timeout" or "Serial port data acquisition failure" in the console. After asking the teacher and trying other methods, in order not to delay the progress of the project, I still chose to use the Windows version of Unity. In addition to realizing serial port data, during this week's experiment, I also realized the control and movement of the main object by the camera in Unity.


---

### Reading & Reflections 
Although these chapters lean more toward practice and methodology, they made me genuinely reflect on the idea that when we “design a game,” what we’re really doing is designing a structure of behavior—a context for action to be triggered.

In particular, when the authors discuss iteration and failure as fundamental components of game design, I was reminded of all the buggy sketches we create in creative computing—those moments when something flickers unexpectedly or a system momentarily freezes. Perhaps these aren’t just errors, but carry their own kind of playability.

In other words, imperfection can be a strategy for experience. Especially when designing works in emotional computing, generative poetry, or data-driven performance, the presence of bugs and glitches can become points of behavioral friction—places where the system “itches” and invites interaction. This challenged me to redefine what we mean by user experience. It doesn’t always need to be smooth—it should be explorable, and it should echo back.

---
### Peer Support

This week we mainly discussed the interaction methods and themes, with the goal of finalizing the theme and main interaction methods of the first project. Therefore, based on the Arduino sensor from last week, we thought of some interesting interaction methods and also listed some themes we wanted to express.

---
#### Interaction method: ####

This week we mainly discussed the interaction methods and themes, with the goal of finalizing the theme and main interaction methods of the first project. Therefore, based on the Arduino sensor from last week, we thought of some interesting interaction methods and also listed some themes we wanted to express.

1. Distance sensor
(——hand approaches the sensor → character continues to move to the left. Hand moves away from the sensor → character continues to move to the right. Hand repeatedly approaches and moves away from the sensor → character repeatedly moves left and right.)

2. Photosensitive sensor 
(——control direction by changing the light intensity → when the light becomes dim, the character moves to the left; when the light becomes brighter, the character moves to the right.)

3. Pressure sensor 
(——foot stepping, interaction method: jumping (similar to hopscotch)

4. Gas sensor 
(plan1-microphone or other components, blowing--unity simulates water waves or similar) (plan2: blowing bubbles)

5. Sound sensor 
(control the movement distance/jump amplitude of the object according to the sound of speaking/knocking sound)

6. Vibration sensor 
(——hand shaking → classify according to the value transmitted by Arduino, and then assign speed value)
(——vibration → add unity to simulate the light on (or other), the ball moves forward; light off → continue to vibrate)

---

#### Theme section ####

1. Inception - Break the dream and wake yourself up - Different dream levels have different loss speeds - The characters can only be forced to wake up when there are collapses and broken buildings in the dream - Dodge left and right, hit objects, and cause the greatest degree of dream collapse

2. Snail and Oriole - Amen, a grape tree in front of the door - The phototropism and wetness of the snail - Climb up - Pressure sensor - Dodge left and right, shrink into the shell

3. Snake - Year of the Snake - Control with gestures or voice - Characters related to snake culture around the world

4. Fire - Fire has always played a vital role in the development of human civilization - Various things extended from fire - Blow to simulate the size of the flame, and control the evolution of civilization by blowing time and size.

---


![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/5b50740991797d6084869a71f4c3e00cb9bef4bf/image/Mpu6050.png)

https://lastminuteengineers.com/mpu6050-accel-gyro-arduino-tutorial/


