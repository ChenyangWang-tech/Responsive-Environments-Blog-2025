# Week 2

### Labs



---

### Reading & Reflections
This piece made me realize that games are not merely a collection of technologies, but a form of cultural expression—perhaps even a kind of emotional architecture. When Pearce speaks of “games as art,” she’s not referring to a genre label like “art games,” but rather suggesting that the form, feedback, and rules of games can themselves act as a narrative medium.

As a student of creative computing design, I often find myself focusing on visuals, code efficiency, and interaction logic. But Pearce’s writing pushed me to step back and ask: “Is it possible for the system I’m designing to evoke something poetic?”

For example, many of our generative design projects are primarily visual explorations. But Pearce’s argument inspired me to ask whether these generative forms could embed narrative structures—an invitation to behavior—rather than being just stylistic outputs. Even when working with tools like Processing or p5.js, could we simulate a sense of play within the system itself, not just something to look at or click?


---

### Peer Support

This week we tried to download Unity. Since I had never used the Mac version before, I didn't know which disk I should store the project files on. After asking another classmate who also used the Mac version, we analyzed and discussed it and finally decided to put the project file document in the user's files.

In addition, we found that Unity requires .net when using vs code. Therefore, after downloading .net, you also need to select the newly downloaded framework through Unity's own settings. That looks like extremely complex.

This week, my partner and I explored some basic sensor components for Arduino and selected potential elements based on our interests and the direction we want to pursue. We have tentatively decided on using sensors such as distance sensors, light sensors, pressure sensors, sound sensors, and vibration sensors. 

Additionally, we watched several videos showcasing projects that combine Unity and Arduino, which broadened our understanding of how these two platforms can be used together. These insights have inspired us in terms of the playability and interactivity of our own project.

Example 1:
![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/124fd98a8c914ac50ea9cce7f841854e05c444fd/image/week2-project%20development1.png)

This is an example of combining Unity with the Arduino vibration sensor. The author makes the vibration sensor generate data by shaking, and applies this data to the player to achieve the effect of obtaining props elements in the game.


Example 2:
![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/b7337d82c10aaa21632ddefd5a5a3edf7b364e8b/image/week2-project%20development2.png)

This is a case of combining Unity with Arduino touch sensor. The author generates data by contacting the touch sensor and applies this data to the player to make it move and jump.

Example 3:
![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/e47b986711ef2a01b0cdf014ac9852a86f7424ee/image/week2-project%20development3.png)

This is a case of combining Unity with Arduino sound sensor. The author makes sound to make Arduino serial port get data, and applies this data to the player, passing the level by the length, volume and loudness of the sound.

In addition, my teammate came up with the idea of using "blowing" as an interactive method. I think it’s a fantastic way to enhance interactivity, and I’m wondering if we can naturally integrate this interaction into our project to make it more innovative and improve the overall user experience.

---

### Project Development

At the beginning of the first project, after discussing with my teammates, we wanted to get rid of the traditional keyboard interaction to let players control the main objects in Unity. Therefore, based on the above ideas, we decided to first determine the main interaction mode and the Arduino components to be selected.

![watch](https://git.arts.ac.uk/23014809/Responsive-Environments-Blog-2024/blob/144b412e4b16aa097a0894392a9c677850fe5409/image/week2%20peer%20support.png)

Next, I will discuss with my teammates the components we want to try, the main interaction methods, and the themes we want to express...

First of all, I want to implement a 3D Unity game controlled by real physical actions by referring to the technologies of other projects. This requires the use of the MPU6050 sensor to collect acceleration data, train a TinyML model to recognize actions, and respond to control character behaviors in Unity.

Reference： https://www.hackster.io/theevildoof/3d-unity-game-using-mpu6050-and-tinyml-tutorial-8e3076

##### Building the terrain
- Download these assets and import them into your project.
- To create a terrainRight-click on the hierarchy view -> 3D object-> terrain.
- To sculpt the terrain Choose a brush of your liking and start painting the terrain.Click on the terrain object -> paint terrain -> raise or lower terrain.
- To add texture to the terrain, and start painting the texture.Click on the terrain object -> paint terrain -> paint texture -> add layer
- To add trees to the terrain and start painting the trees.Click on the terrain object -> paint trees -> edit trees -> add trees
- To add grass onto the terrain and start painting the grass.Click on the terrain object -> paint details -> edit details -> add grass texture -> choose detail texture
  
![cafc2e3b1d9b2243805d6faa6b26b13](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/04012381-bdac-49f2-b50d-a6458855026d)


##### Creating the Player and Input System

* To create a capsuleRight-click on the hierarchy view -> 3D object -> capsule.
* Assign the tag to this capsule over in the inspector.Player
* To add a character controller to this capsule, Right-click on add component -> character controller.
* Make the main camera a child to this game object. Now, change the position of the main camera to X:0, Y:0.6, Z:0

![8a0e7a8c0e7e3ec75f6423fad06f2ae](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/1d381f16-76fb-47fe-a77d-4c361a149d38)

##### The Input system:

* To install the new input system, go to Window -> package manager -> Packages: Unity Registry -> Input System -> install
* Under Assets, create a new folder called Input. Inside the folder, create an Input actions file. In my case, I have named it as .PlayerInput

![image](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/febbbd14-aaf3-4136-bdcf-daf0a055108a)

##### Collecting data for the Tiny ML Model

* Open up the serial plotter and use the below code to figure out a threshold value above which the inference will be called. The following code visualizes the accelerometer data from the MPU6050 sensor
```
//acc_visualize.ino
#include <Adafruit_MPU6050.h>
#include <Adafruit_Sensor.h>
#include <Wire.h>

// instantiates an object of the Adafruit_MPU6050 class
Adafruit_MPU6050 mpu;

void setup(void) {
Serial.begin(115200);

while (!Serial) {
delay(10); // will pause Zero, Leonardo, etc until serial console opens
}

// Try to initialize!
if (!mpu.begin()) {
Serial.println("Failed to find MPU6050 chip");
while (1) {
delay(10);
}
}

mpu.setAccelerometerRange(MPU6050_RANGE_16_G);
mpu.setGyroRange(MPU6050_RANGE_250_DEG);
mpu.setFilterBandwidth(MPU6050_BAND_21_HZ);
Serial.println("");
delay(100);
}

void loop() {
/* Get new sensor events with the readings */
sensors_event_t a, g, temp;
mpu.getEvent(&a, &g, &temp);
/* Print out the values */
Serial.print("AccelX:");
Serial.print(a.acceleration.x);
Serial.print(",");
Serial.print("AccelY:");
Serial.print(a.acceleration.y);
Serial.print(",");
Serial.print("AccelZ:");
Serial.println(a.acceleration.z);
delay(10);
}
```

- log the data, this codes handles the logging of data on the serial monitor.
```
//log_data.ino
#include <Adafruit_MPU6050.h>
#include <Adafruit_Sensor.h>
#include <Wire.h>

Adafruit_MPU6050 mpu;
int count =1;
float x_initial, y_initial, z_initial;
void setup() {
  Serial.begin(115200);
  while (!Serial)
    delay(10); // will pause Zero, Leonardo, etc until serial console opens

  //Serial.println("Adafruit MPU6050 test!");

  // Try to initialize!
  if (!mpu.begin(0x69)) {
    //Serial.println("Failed to find MPU6050 chip");
    while (1) {
      delay(10);
    }
  }
  //Serial.println("MPU6050 Found!");

  mpu.setAccelerometerRange(MPU6050_RANGE_8_G);
  Serial.print("Accelerometer range set to: ");
  switch (mpu.getAccelerometerRange()) {
  case MPU6050_RANGE_2_G:
    Serial.println("+-2G");
    break;
  case MPU6050_RANGE_4_G:
    Serial.println("+-4G");
    break;
  case MPU6050_RANGE_8_G:
    Serial.println("+-8G");
    break;
  case MPU6050_RANGE_16_G:
    Serial.println("+-16G");
    break;
  }
  mpu.setGyroRange(MPU6050_RANGE_500_DEG);
  //Serial.print("Gyro range set to: ");
  switch (mpu.getGyroRange()) {
  case MPU6050_RANGE_250_DEG:
    //Serial.println("+- 250 deg/s");
    break;
  case MPU6050_RANGE_500_DEG:
    //Serial.println("+- 500 deg/s");
    break;
  case MPU6050_RANGE_1000_DEG:
    //Serial.println("+- 1000 deg/s");
    break;
  case MPU6050_RANGE_2000_DEG:
   // Serial.println("+- 2000 deg/s");
    break;
  }

  mpu.setFilterBandwidth(MPU6050_BAND_21_HZ);
 // Serial.print("Filter bandwidth set to: ");
  switch (mpu.getFilterBandwidth()) {
  case MPU6050_BAND_260_HZ:
   // Serial.println("260 Hz");
    break;
  case MPU6050_BAND_184_HZ:
    //Serial.println("184 Hz");
    break;
  case MPU6050_BAND_94_HZ:
    //Serial.println("94 Hz");
    break;
  case MPU6050_BAND_44_HZ:
    //Serial.println("44 Hz");
    break;
  case MPU6050_BAND_21_HZ:
   // Serial.println("21 Hz");
    break;
  case MPU6050_BAND_10_HZ:
  //  Serial.println("10 Hz");
    break;
  case MPU6050_BAND_5_HZ:
    //Serial.println("5 Hz");
    break;
  }

 // Serial.println("");
  delay(100);
  calibrate_mpu();
  
}

void loop() {
  detect_motion();
  
}

void read_data(){
  
  for(int i =0;i<40;i++){
  sensors_event_t a, g, temp;
  mpu.getEvent(&a, &g, &temp);
 
  Serial.print(a.acceleration.x );
  Serial.print(",");
  Serial.print(a.acceleration.y );
  Serial.print(",");
  Serial.println(a.acceleration.z);
  delay(10);
  }
  Serial.println("
```

- Once I get data from the serial monitor, copy-paste them into a .csv file
- 
![f23d3e6372b24b0c6f57829162e1c30](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/0e501b4e-255b-4491-87c6-c6039a7f12f0)

![410ea8c37833bbf962e34241fb0e045](https://git.arts.ac.uk/24001444/Responsive-Environments-Blog-2024/assets/1324/7fffc716-ffa5-425f-8d42-497e65e9eb49)

##### Making the Machine Learning model

Open up this colab notebook, run the cells and download the model.h file from the sidebar.

https://colab.research.google.com/drive/141epsv-ljGEkWQwMZ51yCyyq6OlITmcF?usp=sharing#scrollTo=uijwwtyVo1W2

But unfortunately, even though I have saved the data files and incorporated them into machine learning, the training results have always been unsatisfactory. So I decided to start anew and look for other solutions

---
