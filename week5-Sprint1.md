# Sprint 1 Documentation

## Project Title: A courier floating in the Arctic

### Team members: 

   23014809 Jinjing Zhou
   
   24001444 Chenyang Wang

---

## Overview & Project Description

The protagonist of the game is a drifting delivery box that has found itself in the Arctic. To survive, it must search for capsules in the cold and desolate environment, avoid obstacles, withstand storms, and prevent itself from falling into the water. Throughout this journey, an Arduino MPU6050 will be placed on the player’s head, requiring them to coordinate their head and neck movements—turning left, right, forward, and backward—to allow the MPU6050 to detect displacement and angle changes, thereby experiencing the struggle of navigating through the drift. Additionally, this control method, which relies on head and neck movement, can also help alleviate neck strain and relax tense muscles over time.

The game is not just a survival challenge but also a metaphor for life. The delivery box symbolizes a lost individual searching for a place to belong in an unknown journey. Environmental changes and obstacles represent the hardships and uncertainties of reality, while the capsules serve as a source of hope, sustaining the will to move forward.

Ultimately, whether the box finds its destination or continues drifting depends on the player’s choices. The game conveys the message that being lost is not the real fear—stagnation is. Finding direction amid drifting and rescuing oneself in adversity, every decision made can change one’s fate.

---
## Supplies & Materials

### Components Used:  

Arduino Board: Arduino Leonardo;

Arduino Components: Arduino Mpu6050 (Used to sense the changes in displacement and angle);

Application Software: Arduino IDE, Unity;

Additional Materials: jump cable, insulation tape, hairpin;


### Images:  

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/7f2ceecb152ecb67bfaf8d0ee4bb68e2e1f2713b/image/week5-sprint-material.jpg)

---

## Process

### Step 1

Firstly, we listed some themes we want to do:
1. Inception - The ultimate goal of the game: break the dream and wake yourself up; different dream levels have different loss rates

   the scene in the game: the dream needs to collapse, buildings need to be broken, etc., so that the character can be forced to wake up

   dodge left and right, hit objects, and cause the greatest degree of dream collapse.

2. Snail and oriole - (a Chinese nursery rhyme: Amen, a grape tree in front...)

   simulate the snail's phototropism and preference for moisture - climb up;
   
   When the pressure sensor is pressed: crawl left or right; when not pressed, dodge and retract into the shell.

4. Snake - Chinese Lunar Year of the Snake;
   
   Control with gestures or voice - roles related to snake culture around the world;

5. Fire - Reason: Fire has always played a vital role in the development of human civilization; Various things extended from fire;
   
   Interaction method: Blow air to simulate the size of the flame, and control the evolution of some totems by blowing time and 
   blowing size.

6. A courier floating in the Arctic - The player's limbs or head control the movement of the main character in the game, and experience a series of emergencies such as collection, exploration, etc. during the game.
   
   ... 
   

### Step 2

Then, my teammates and I screened some Arduino components that we wanted to use, found some corresponding specific components analyzed and summarized their functions.

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/96d1cc74bee90b9f523fcc7cc9282bcfb6c9f600/image/Week5-sprint1-Arduino%20Component%20Choosing.png)


### Step 3

After comparing and analyzing the content of the first and second steps, we finally chose to combine the six themes of the first part with the first element of the second part, and then proceed to the next step on this basis.

We then purchased an Arduino MPU6050 component online and soldered it.

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/59c192b147333a5b46b35f2b4bae048ace2e1a5d/image/week5-sprint1-solderedjpg.jpg)

I also learned about the MPU6050 from the Arduino introduction page (https://lastminuteengineers.com/mpu6050-accel-gyro-arduino-tutorial/), downloaded the relevant resource library in the Arduino IDE, and verified whether the Arduino MPU6050 can work properly through the test code.

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/f6bad20be841aa8222652269290b7ba37bfe6bae/image/week5-sprint1-connect.jpg)

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/119e9a022a2a8866e9990e0264ed3ae8892d9505/image/week5-sprint1-library%20install.png)


```
#include <Adafruit_MPU6050.h>
#include <Adafruit_Sensor.h>
#include <Wire.h>

Adafruit_MPU6050 mpu;

void setup(void) {
	Serial.begin(115200);

	// Try to initialize!
	if (!mpu.begin()) {
		Serial.println("Failed to find MPU6050 chip");
		while (1) {
		  delay(10);
		}
	}
	Serial.println("MPU6050 Found!");

	// set accelerometer range to +-8G
	mpu.setAccelerometerRange(MPU6050_RANGE_8_G);

	// set gyro range to +- 500 deg/s
	mpu.setGyroRange(MPU6050_RANGE_500_DEG);

	// set filter bandwidth to 21 Hz
	mpu.setFilterBandwidth(MPU6050_BAND_21_HZ);

	delay(100);
}

void loop() {
	/* Get new sensor events with the readings */
	sensors_event_t a, g, temp;
	mpu.getEvent(&a, &g, &temp);

	/* Print out the values */
	Serial.print("Acceleration X: ");
	Serial.print(a.acceleration.x);
	Serial.print(", Y: ");
	Serial.print(a.acceleration.y);
	Serial.print(", Z: ");
	Serial.print(a.acceleration.z);
	Serial.println(" m/s^2");

	Serial.print("Rotation X: ");
	Serial.print(g.gyro.x);
	Serial.print(", Y: ");
	Serial.print(g.gyro.y);
	Serial.print(", Z: ");
	Serial.print(g.gyro.z);
	Serial.println(" rad/s");

	Serial.print("Temperature: ");
	Serial.print(temp.temperature);
	Serial.println(" degC");

	Serial.println("");
	delay(500);
}
```


https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/assets/1317/d771c96b-8a19-48c3-8bf7-4b5f0e7f5be2

https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/assets/1317/44bbe8c4-8adb-4139-9454-8bda0340173c



Then, we tried to get the data from Arduino by writing a script in Unity and make the data work on the player. The main steps are as follows:

1. Test that Arduino transmits data normally;

2. Create an empty object in Unity, rename it to "SerialReaderObject", create a script on this empty object, and write the following code;

3. Click the Run button in Unity to test.

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/b911af8c455869dcec22c6573002c8cce10b6a7e/image/week4-unity%20data%20gained%20from%20arduino.png)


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

### Step 4

In this part, my teammates and I discussed the visual style of the game. First, we found some visual references of different styles, such as low-polygon style, pixel style, cartoon style and hand-painted style. I personally think that any art style plays a pivotal role in the game production process. Game interaction is important, but the art style can make players interact smoothly. Therefore, after comparing our first project, we chose the low-polygon style. Because this game uses Arduino data to control the movement and vision of the main object, too complex visual styles may visually disturb the players.

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/882fbc4f4c96573b2658acf9e0fe42f1563b1085/image/week5-sprint1-visual%20style.jpg)

---

## Video Demonstration

https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/assets/1317/5c252e2d-9cde-4d2a-afb1-4cd1ebf2cfba

---

## Final Images


![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/2fe2b566fde5661ba9229a4984a9cbcdd8396ed7/image/week5-sprint1-01.png)

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/2fe2b566fde5661ba9229a4984a9cbcdd8396ed7/image/week5-sprint1-02.png)

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/2fe2b566fde5661ba9229a4984a9cbcdd8396ed7/image/week5-sprint1-03.png)

---

## Arduino Code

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

## Link to Unity Files

https://www.dropbox.com/scl/fi/da2k5oomathgkc421l8o7/sprint1.zip?rlkey=4m1228j46sa3k3x6tirnbsp3o&st=0wei7fdh&dl=0

---

## Design Justification 

This project uses a head-mounted MPU6050 sensor to control movement, creating a strong connection between physical motion and emotional experience. Players guide a drifting delivery box in the Arctic through head and neck movements, offering an immersive interaction while helping to relieve neck tension. The box symbolizes a lost individual, the capsules represent hope, and the harsh environment mirrors real-life struggles. By translating body movements into real-time responses, the game strengthens emotional resonance and embodiment. The ending depends on the player’s choices, delivering the message that being lost isn’t the real fear—stagnation is. It encourages finding direction through motion and self-agency.

## Reflection

I wanted to use this control method—head and neck movements—to establish a deeper connection between the body and emotion. So often we find ourselves stuck in front of screens, hunched over our phones or computers, with stiff necks and tense shoulders. That physical tightness feels like a metaphor for life itself. You want to move forward, but something within you holds you back. Through this game, I hope players can slowly shift their attention back to their bodies—not through forceful actions like punching or jumping, but through gentle, intentional turns of the head, as a way to search for direction.

That said, the result this time wasn’t entirely what I hoped for. Honestly, I feel the emotional layer isn’t fully expressed yet. It hasn’t quite come through visually, sonically, or through the interactive feedback. There’s a risk that players might just feel like they’re completing a task—guiding a drifting box—without truly sensing that they are using their own body to search for hope. And that feeling, that emotional resonance, is exactly what I want to improve next.

I’m considering adding more environmental feedback—perhaps wind sounds that respond to the intensity of the player’s movement, harsher blizzards when the player remains still, or a soft glow or chime when the box nears a capsule. These elements don’t have to be overt, but they could help players subconsciously feel that “every movement I make is shaping the story.”

Another area I want to improve is the sensor’s data response. While the MPU6050 does detect angles, its sensitivity and accuracy can sometimes fluctuate—especially when the movements are subtle. The system might misinterpret the player’s intent. I’m thinking about implementing a filtering algorithm or adding a calibration function to reduce drift and increase consistency. After all, this game is about finding a sense of control. If the system itself feels unreliable, it goes against that very intention.

Looking ahead, I also want to make the project more open-ended. Right now, it’s a fairly linear journey. But I wonder—what if the player could stray off course, into more abstract or symbolic side paths? Wouldn’t that encourage them to take more agency in “choosing direction”? Maybe not every path will contain a capsule, but every path could still hold meaning.

---
