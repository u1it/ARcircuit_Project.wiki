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
***
>### Implementation
- App Development Part
    - AR in Mobile Application
    
       Previously, AR Core provided by Android was intended to be used, but most Android devices now cannot install AR core, so they had to explore new libraries. Then,  we found that ar could be implemented through the reaction native's viroar, and started to implement development.
    
       First of all, AR was unable to use an emulator because it needed camera support, and it could be checked by connecting a device.
    Since the various package version information supporting the Viro AR library was limited, it went through a lot of trial and error, and through this, it found the version information running Viro AR completely.
    
       ViroARScene Navigator was applied to use custom 2D components in Viro, and ViroARScene was used to render and control AR nodes.
    In ViroARScene, various custom graphics settings such as light sources and camera perspectives could be applied.
    Each AR model is converted into a model within ViroNode, which uses gltf.
    
       ```jsx
       <ViroARScene ref={(scene)=>{this.scene = scene}} onClick={this._onClick}>
                       <ViroAmbientLight color={"#aaaaaa"} influenceBitMask={1} />
                       {getComponentList}
       </ViroARScene>
       ```
    
    - StoryBoard
    
    
       ![스크린샷 2023-06-10 오전 12 43 35](https://github.com/ua1it/ARcircuit_Project/assets/31121701/6ae691e3-1f9a-410e-b3ff-c8163517e04e)

       AR View is applied in the Home Screen to distinguish between Detect and Base.    
       - Detect is to detect devices that exist
       - Base starts from scratch.
    - Device Camera Operation
    
       Now, it is necessary to send the user's camera screen to the server to recognize the board or recognize the user's hand movements, and in this process, Viro Camera and the user Camera provide different Views and found that the frames are different. We couldn't drive both at the same time.
    
       Therefore, a method of controlling the web-linked screen by operating an opencv by linking a mobile phone camera to the web has been devised.
    
       The method was to control the cell phone on the web through scrcpy.

       ![스크린샷 2023-06-10 오전 12 48 16](https://github.com/ua1it/ARcircuit_Project/assets/31121701/b3d342ec-6afe-4d32-bc36-49fecf52f271)
    
       1. Camera navigates plane when app launches.
       2. Smile AR model appears when the user clicks on the screen after plane navigation
    - Detection Operation

       When the user tries to detect the components using the camera the server gets a screenshot of the camera. And using best.pt that we trained, 
       detect the components and present the list.


***
>### Demo video
***
>### Technology


* Detection Part

![image](https://github.com/ua1it/ARcircuit_Project/assets/75177296/09d10f55-06e8-4e4f-b818-f68033eabdaf)

>We think yolo's simple processing would be good because we need to provide quick parts after inputting the input.

>This model will provide the components list for the user.

![image](https://github.com/ua1it/ARcircuit_Project/assets/75177296/5ce4d5c8-5b27-490c-b000-54bbddd56601)

>We used about 2760 custom images for training.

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

>### Marketing
> Write about Marketing part
***
>### References