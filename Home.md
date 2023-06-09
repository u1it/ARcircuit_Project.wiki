Welcome to the Electronic-circuit-education wiki!

***

>### Background

* Non-face-to-face classes require practice, such as assembling electric circuits, which are difficult to learn.
* the method of circuit construction such as soldering when manufacturing circuits is related to safety issues
* Debugging is difficult when wiring or disconnection occurs.
* It is difficult for an individual to obtain components directly.

***

>### Introduction

* Educational content to check current flow, input, output, and measured values ​​after circuit practice in virtual reality based on input circuits
* By recognizing assembling the electronic circuit, present the information and how-to manual of components is assembling
* Recognize hand circuits or real circuits and provide virtual components to users
* In virtual reality, users assemble electrical circuits
* After assembling, check the current flow, input, output, and measured values ​​and compare it with the input circuit.

***

>### Team Member

* 201533636 김승호
* 201835429 김윤호
* 202035307 김경민
* 202035362 이소현

***

>### Objective

* The efficiency of the class is increased, and it contributes to arousal of interest and improvement of understanding.
* Circuit design practice learned, in theory, can be practiced using virtual components
* It is possible to learn by using the system without teaching materials
* Increase realism by providing realistic three-dimensional learning information through the characteristics of providing direct operability and interaction to users
* High-risk cost replacement
* Inducing proactive and active learning
***
>### Technical flow
![image](https://github.com/ua1it/ARcircuit_Project/assets/75177296/5de5a245-ef10-47b1-adf3-a4fab7846379)
>### How to start
>### UI/UX & feature
>### Demo video
>### Technology

* Detection Part
![image](https://user-images.githubusercontent.com/75177296/173188274-538ff20e-5cea-41e0-bbb9-def4f7a57b66.png)

>We think yolo's simple processing would be good because we need to provide quick parts after inputting the input.

>For education, it is expected that it will be good to hold a bounding box as there are many cases of assembling an electric circuit on a breadboard.

* Graphic Part
>Use AR visualizaion's key technologies
>   
>1) 3D Position Tracking : For analyzing specific spaces and sensor data and calculates three-dimensional locations in real time. Through this technology, real-time 3D content rendering suitable for camera location and user posture will be possible.
>2) Gesture Recogniton(User Interface) : Recognizes the Hand Event through the display and is used to implement UI functions such as Click/Drag/Select is possible to control virtual objects and increase user convenience and immersion through natural interaction.
>3) Graphic Processing : 3D modeling and rendering technology to secure realistic 3D images and content optimized for AR environments. Use a blender if the desired set not existed and need 3D modeling.

>Unity AR Foundation provides various resources and technologies in the form of SDK for AR content production. 
>and MonoBehaviours for creating ARCore and ARKit apps that use core features shared by both platforms.

![ARFoundationSupportedPlatforms](https://user-images.githubusercontent.com/44600564/173209566-9e5b0f24-f36e-4288-bbab-e873aaa4969a.png)

>However, ARCore does not provide an environment to recognize real-time 3D objects.
>ARKit provides a development environment for object tracking (3D object detection) from World Tracking.

>As a result of the Scanning and Detection 3D Objects Sample Code test, the recognition rate is not bad, so it should be developed in an iOS environment.

![Manomoton](https://user-images.githubusercontent.com/44600564/173209905-f6e5a2e1-dc5c-4287-b4c4-a0bcbf8e9888.png)

>Maybe we use ManoMotion SDK Community Editon for manipulate Virtual Object with user hands.
>
>ManoMotion enables real-time 2D/3D hand tracking and gesture control Minimal computing and power requirements Standard sensors, no dedicated hardware.

>### References