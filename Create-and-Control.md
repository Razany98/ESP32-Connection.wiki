# Getting Started with ESP32 

ESP32 is a low-cost, low-power Microcontroller with an integrated Wi-Fi and Bluetooth.
For how ESP32 is used in robotics, I think this article will help you better: [The 10 best robotics projects](https://www.makeuseof.com/best-esp32-robotics-projects/#:~:text=ESP32%2DCAM%20AI%20Robot&text=Through%20the%20use%20of%20the,if%20certain%20conditions%20are%20met.)

  ## Lets Start!

* First thing you have to do is downloading the Arduino IDE software, it will make it easy to upload your code to the board.
You can download it from here: https://www.arduino.cc/en/software 

* After downloading you will get the main page: 

![لقطة الشاشة 2022-07-02 041648](https://user-images.githubusercontent.com/94874806/176986160-0c75dafd-1f67-4cb1-a488-25efc85855ba.png)

* Then go to File and Preferences 

![PHOTO-2022-07-02-06-05-19](https://user-images.githubusercontent.com/94874806/176985773-fca7f8fb-c52f-4d60-875d-ab54b73b1523.jpg)

* After that you will need to upload the board package. You can simply paste the following link to the place labeled below: 

https://dl.espressif.com/dl/package_esp32_index.json 

![6DF3D5D3-9918-486A-933B-80267F206F08](https://user-images.githubusercontent.com/94874806/176985881-bb3fb2ed-c03b-40f2-8cdc-8307a8116201.JPEG)

* For installing the board, go to tools, Arduino board, Board Manager, and look for the piece and install it as below : 

![3B5CFA4D-A769-4B23-B2B3-71123E8AC7AC](https://user-images.githubusercontent.com/94874806/176985899-672ecb5b-8464-4d00-a11d-9967aa5c3abe.JPEG)

* Once again, go to Arduino board from tools and choose 'WEMOS D1 MINI ESP32'.

![AC30A8DD-8280-4C30-9191-BAEA2BA40DB9](https://user-images.githubusercontent.com/94874806/176985912-91f79022-893c-483c-9250-298522ab124b.JPEG)

* Then choose your port from tools (in our case it is COM3).


### SOOOOO, Here is the exciting Part! :)
In order to control your board programmatically, go to File - Example - Basic - Blink as follows: 

![2199A74E-9E93-4252-B81E-80DC12DF5116](https://user-images.githubusercontent.com/94874806/176985937-b083acf8-6271-4f93-88e5-999e17eff77f.JPEG)

A page with simple codes will open, and to control the blinking of the ESP32 you may play a little with the loop function code either to increase the delay or decrease it.  

![2040D717-E374-479F-9515-A3598E2BB54B](https://user-images.githubusercontent.com/94874806/176985946-7d393e82-65ab-4d2d-be48-47ad22826dbe.JPEG)

When you finish, press the uploading arrow on the above tool bar to send the commands to the board. 

*Note: make sure you wiredly connected the board to the computer while you are working. :) 

* This is the result when me and my team made the delay 100s: 

https://user-images.githubusercontent.com/94874806/176986061-3fdccd79-6956-4b16-8248-79980b029ed5.MP4


### Hope this was helpful :) 

