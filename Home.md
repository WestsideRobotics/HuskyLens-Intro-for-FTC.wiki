# HuskyLens Intro for FTC

<!-- 
This text does not appear at the published wiki.

v01 10-15-2023 posted first draft

v02 10-15-2023 added 2 wiring images from @texasdiaz

-->

## Introduction

This is a simple tutorial to introduce the use of [**HuskyLens**](https://www.dfrobot.com/product-1922.html) in FIRST Tech Challenge ([**FTC**](https://www.firstinspires.org/robotics/ftc)).

<p align="center">[[/images/020-HuskyLens-dual.png]]<p>

Basic support for this **vision sensor** was added to the FTC SDK version 9.0 in September 2023 with the CENTERSTAGE robot game kickoff.

HuskyLens makes extensive use of **on-board programming** to perform AI-assisted learning, vision processing and recognition.  It plugs into an **I2C sensor** port of a REV Control Hub or REV Expansion Hub.

HuskyLens is **not a USB webcam**, and **does not use** the FTC [VisionPortal](https://ftc-docs.firstinspires.org/en/latest/apriltag/vision_portal/visionportal_overview/visionportal-overview.html) software or the FTC [Machine Learning](https://ftc-docs.firstinspires.org/en/latest/ftc_ml/index.html) software.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/HuskyLens-Intro-for-FTC/wiki#huskylens-intro-for-ftc]]</i><p>

## Electrical Connection

You will need a **custom adapter cable** to connect the HuskyLens to an I2C port on a REV Control Hub or Expansion Hub.  The 4 wires/pins of the HuskyLens connector are not in the same order/position as the 4 pins on the REV Hub.

Three of the wires have **the same color** as wires in the REV sensor cable.  Your custom cable should connect **red to red**, **black to black**, and **blue to blue**.  This leaves only the HuskyLens **green wire**; connect it to the REV **white wire**.  <i>Simple!</i>

This tutorial does **not** cover the (many) ways to:

- modify an existing cable (change pin order in one connector), **OR**
- fabricate a custom cable, with:
   - soldering
   - crimped connectors
   - lever nuts (example below)

FTC Game Manual 1 allows this work, but teams must ensure high quality for robot competition all season.

<p align="center">[[/images/060-adapter.png]]
<br><i>image credit: <a href="https://github.com/texasdiaz" target="_blank">@texasdiaz</a></i></p>

<i> To confirm these wiring instructions are correct, you could study the [**HuskyLens documentation**](https://wiki.dfrobot.com/HUSKYLENS_V1.0_SKU_SEN0305_SEN0336#target_3) and the [**REV Hub documentation**](https://docs.revrobotics.com/duo-control/sensors/i2c#wiring).  You will see the following "pinout" info:
- HuskyLens **green** wire 1 ("T") SDA or data == REV Hub **white** wire 3 "SDA" or data
- HuskyLens **blue** wire 2 ("R") SCL or clock == REV Hub **blue** wire 4 "SCL" or clock
- HuskyLens **black** wire 3 ("-") GND or ground == REV Hub **black** wire 1 "GND" or ground
- HuskyLens **red** wire 4 ("+") VCC or +3.3-5VDC == REV Hub **red** wire 2 "3.3V" or Vcc
</i>

<p align="center">[[/images/070-ports.png]]
<br><i>image credit: <a href="https://github.com/texasdiaz" target="_blank">@texasdiaz</a></i></p>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/HuskyLens-Intro-for-FTC/wiki#huskylens-intro-for-ftc]]</i><p>

## Configuration

Plug the HuskyLens into a REV Hub I2C port, using your new adapter cable.  The REV Hub probably has a built-in IMU, using I2C Port 0 on Bus 0 (labeled "0" on the Hub).  Consider plugging into any **other** I2C Bus (labeled 1, 2 or 3), to avoid (unlikely) overload of data traffic.

On the Driver Station, touch the three-dots menu, and `Configure Robot`.

Edit an existing (correct) configuration, or touch `New`.  Touch `Scan`, then navigate (through the Portal level) to the specific `Expansion Hub` or `Control Hub` with the HuskyLens plugged in.

Select `I2C Bus 3` or whichever Bus number has the HuskyLens plugged in.

<p align="center">[[/images/120-DS-config.png]]<p>

Touch `Add`, and select device "HuskyLens" from the drop-down list for Port 0 (or first available port).  Type the device name "huskylens", as expected by the Sample OpMode.

Touch `Done` several times, then `Save`, to save and name/rename this updated robot configuration.  Touch the DS "Back" arrow, returning to the DS app's home screen.

Confirm that your new configuration is shown on-screen as the active configuration.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/HuskyLens-Intro-for-FTC/wiki#huskylens-intro-for-ftc]]</i><p>

## Sample OpMode

Connect your programming computer to the Robot Controller, and open the programming software.  This tutorial uses **FTC Blocks**.

<i>**OnBot Java** and **Android Studio** users will be able to follow along, since the Java Sample OpMode is the same.</i>

In FTC Blocks, create a new OpMode using the sample called "SensorHuskyLens":

<p align="center">[[/images/140-Sample-Blocks.png]]<p>

Change the OpMode type from `TeleOp` to `Autonomous`, since this sample does not use the gamepads.

<p align="center">[[/images/160-Algorithm-Blocks.png]]<p>

Notice the default algorithm here is `TAG_RECOGNITION`, which simply detects any (common) AprilTags in the sensor's field of view.  This recognition is unrelated to the FTC game CENTERSTAGE and its 10 AprilTags wih metadata.  Instead, this is a simple built-in, generic function of HuskyLens, used here only to validate the sensor's operation.

<i>For AprilTag recognition and navigation, FTC teams may find much more value from a UVC webcam and the FTC [**VisionPortal**](https://ftc-docs.firstinspires.org/en/latest/apriltag/vision_portal/visionportal_overview/visionportal-overview.html) software.  An FTC robot may use HuskyLens **and** USB webcams.</i>

Click `Save OpMode`, then select and run this Opmode from the Driver Station.  After touching the Start arrow, point the HuskyLens at any AprilTag from the common 36h11 family:

<p align="center">[[/images/210-AprilTag-double.png]]<p>

The HuskyLens' small screen will show the recognized AprilTag, surrounded by a thin white Bounding Box.

Here's the corresponding DS Telemetry:

<p align="center">[[/images/220-DS-1-big-AprilTag.png]]<p>

The data includes:
- number of objects (called "blocks") detected
- ID code of object (might not be correct or meaningful)
- size of Bounding Box, in pixels, with X and Y origins at the top left
- center position of Bounding Box, in pixels

<i>The HuskyLens device screen is 320 x 240 pixels, with center at position (160, 120).</i>

<i>**Congratulations!**</i>  At this point, you have validated the HuskyLens device, its connection to the REV Hub, and the Sample OpMode program.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/HuskyLens-Intro-for-FTC/wiki#huskylens-intro-for-ftc]]</i><p>

## AprilTag Detection

Now you can test whether the HuskyLens can detect the AprilTag's position on the CENTERSTAGE Spike Marks.  This is not a real game scenario, since a Team Prop (Team Game Element) cannot use an AprilTag.  This simply verifies whether your robot could aim the HuskyLens to "see" 2 or 3 Spike Marks in a single view.

<p align="center">[[/images/230-3-tags-double.png]]<p>

Here the HuskyLens was placed in a feasible position, about 10 inches from the mat, near the middle of the foam tile before the Spike-Mark tile.  The view **does include** the middle of all three Spike Marks.

All three AprilTags were recognized:

<p align="center">[[/images/235-DS-3-AprilTag.png]]<p>

This validates the possibility that HuskyLens could recognize a trained object in one of various known positions -- useful for the Autonomous phase of the CENTERSTAGE game.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/HuskyLens-Intro-for-FTC/wiki#huskylens-intro-for-ftc]]</i><p>

## Color Training

Soon you will try a different algorithm called `COLOR_RECOGNITION`.  But first you need the HuskyLens to "learn" a color, using its built-in AI feature.

Choose any object, about 3 to 4 inches in size, that's completely one color -- any color.  Here we use a flat square beverage coaster (LEGO!), with a uniform **red color**.

Place this object in the position and lighting that you expect to use for detection.  This could be on a CENTERSTAGE Spike Mark, if available.

<p align="center">[[/images/240-red-color-ID.png]]<p>

In the above image, the trained color is shown as **`Color:ID1`** with a rectangular Bounding Box.  The following steps describe how to do this training.

<i>The **HuskyLens instructions** for learning a color are [**posted online**](https://wiki.dfrobot.com/HUSKYLENS_V1.0_SKU_SEN0305_SEN0336#target_19).  You could try to follow those, or use the equivalent description here.</i>

On the top of the HuskyLens, the wheel at the left side is called the **Function button** (actually a dial and button).  At the right side is the small **Learning button**.

Dial the Function button to the right or left until **"Color Recognition"** is displayed at the bottom of the screen.

<i>This is Step 1 only, under `Operation and Setting` of the HuskyLens instructions.  For now, do not try to "learn" more than one color with Steps 2-4.</i>

Point the plus-sign "+" icon in the center of the HuskyLens screen at your object's main color area.  A white frame appears on the screen, targeting the main color.  Aim the HuskyLens so the white frame includes only the target color.

<i>This is Step 1 of `Learning and Detection`.  Next comes Step 2, Color Learning.</i>

With the main color framed, **long press** (press and hold) the small **Learning button** (right side). A yellow frame is displayed on the screen, indicating that HuskyLens is learning the color. During this long press, move the HuskyLens while pointing at the color area, to let HuskyLens learn the color from various distances and angles. Then, release the Learning button to complete learning that color.  Do not press the button again (ignore the prompt); allow the 5-second time-out to finish.

The long-press learning period can last for just a few seconds.  After releasing the Learning button, you allowed the training to time-out -- no more colors to learn.   Training is done!

As shown above, the trained color will be shown on-screen as **`Color:ID1`** with a rectangular Bounding Box.  This "block" (of color) will be reported in the Sample OpMode (next step).

If you want to do this over again, short-press the Learning button, then short-press again to **Forget** the learned color(s).  This will make the plus-sign "+" icon appear again.  Aim the plus-sign at the center of the color area, and repeat the learning (long-press the Learning button).  Release and let the time-out finish.

<i>HuskyLens documentation refers to the color zone as a "block" of color.  This is not the same as a physical block or cube.  HuskyLens uses the same word "block" for recognitions.</i>

Note the official warning:

> "Color recognition is greatly affected by ambient light. Sometimes HuskyLens may misidentify similar colors. Please try to keep the ambient light unchanged."

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/HuskyLens-Intro-for-FTC/wiki#huskylens-intro-for-ftc]]</i><p>

## Color Detection

Aim the HuskyLens at one or more of your color-trained objects.

<p align="center">[[/images/250-two-red.png]]<p>

As shown above, the HuskyLens should recognize and label your colored objects with **`Color:ID1`**.  Here, both red objects are identified (yellow arrows).

In the programming software (same OpMode), now select a different algorithm called `COLOR_RECOGNITION`:

<p align="center">[[/images/245-Color-Algorithm-Blocks.png]]<p>

Save this OpMode, then select and run it on the Driver Station.  Make sure the active configuration includes the HuskyLens.

<p align="center">[[/images/260-DS-two-red.png]]<p>

As shown above, the OpMode provides the size and location of the white Bounding Boxes (called "blocks").

Even if your Team Prop's color closely matches the color of the red or blue Spike Mark, you could write OpMode code to reject the narrow shape (aspect ratio) of an empty Spike Mark's Bounding Box.

Here's an example with a trained **blue object**:

<p align="center">[[/images/270-two-blue-double.png]]<p>

Both blue objects were recognized by the OpMode:

<p align="center">[[/images/280-DS-2-blue.png]]<p>

Again, your code can evaluate the size and location of any provided Bounding Box, to verify a "real" recognition of your object.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/HuskyLens-Intro-for-FTC/wiki#huskylens-intro-for-ftc]]</i><p>

## Competition Notes 

### 1. Team Prop

Now you are ready to experiment with color recognition of an actual Team Prop, also called a Team Game Element.  Study [**Game Manual 1**](https://www.firstinspires.org/resource-library/ftc/game-and-season-info) and the [**FTC Q&A**](https://ftc-qa.firstinspires.org/) for the Team Prop requirements.  Choose your shades of "red" and "blue" (see note below), and follow the same steps as above.

### 2. Color

The above trained **blue object** is not the same shade of blue as the blue Spike Mark.  This difference increases the chance of a distinct and correct recognition of the object color.

[Game Manual 1](https://www.firstinspires.org/resource-library/ftc/game-and-season-info) (Rule TE2) specifically allows the Team Prop to be a different shade of Red or Blue, compared to the official tape color of Spike Marks:

> "The Team Game Element may include multiple shades of the assigned color."

...and emphasized in the [**FTC Q&A**](https://ftc-qa.firstinspires.org/qa/15):

> "Light blue and pink are acceptable colors providing it is obvious to the field personnel which alliance the Team Prop belongs to."

### 3. Lighting

The HuskyLens documentation provides a warning (shown above) that ambient lighting can impact recognition of a trained color.

For this reason, competition training should ideally be done with the Team Prop (Team Game Element) on the Spike Mark, and the HuskyLens in its planned match start position, "on-robot".

Also, the trained ambient lighting must be similar to expected match conditions.  This may suggest performing the final color-training as part of tournament or match set-up.  With practice, it could be done in a few seconds.

### 4. Programming

In this Sample OpMode, the main loop ends only upon touching the DS Stop button.  For competition, teams should **modify this code** in at least two ways:

- for a significant recognition, take action or store key information -- inside the FOR loop

- end the main loop based on your criteria, to continue the OpMode

As an example, you might set a Boolean variable `isPropDetected` to `true`, if a significant recognition has occurred.

You might also evaluate and store which randomized Spike Mark (red or blue tape stripe) holds the Team Prop.

Regarding the main loop, it could end after the HuskyLens views all three Spike Marks, or after your code provides a high-confidence result. If the HuskyLens' view includes more than one Spike Mark position, perhaps the **Bounding Box** size(s) and location(s) could be useful.  Teams should consider how long to seek an acceptable recognition, and what to do otherwise.

In any case, the OpMode should exit the main loop and continue running, using any stored information.  More suggestions (from a previous season) are [**here**](https://github.com/WestsideRobotics/AprilTags-for-FTC-Blocks/wiki#modify-for-autonomous).

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/HuskyLens-Intro-for-FTC/wiki#huskylens-intro-for-ftc]]</i><p>

## Object Training

This tutorial ends with HuskyLens **color training**.  Now you are familiar with the basic steps for HuskyLens operation, training, and FTC programming.

You are encouraged to proceed with training the HuskyLens to recognize an **actual object**.  This could be one of its 20 pre-trained models ("Object Recognition") or a **custom model or image** that you train ("Object Classification").  In each case, follow a process similar to color training, using the [**HuskyLens documentation**](https://wiki.dfrobot.com/HUSKYLENS_V1.0_SKU_SEN0305_SEN0336).

You may find that HuskyLens **object recognition** provides more (educational) exposure to the process of AI and Machine Learning, along with more reliable results than color recognition.

Best of luck this season!

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/HuskyLens-Intro-for-FTC/wiki#huskylens-intro-for-ftc]]</i><p>


============

<i>Questions, comments and corrections to westsiderobotics@verizon.net</i>

