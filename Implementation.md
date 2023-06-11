> ### Technical flow
![image](https://github.com/ua1it/ARcircuit_Project/assets/75177296/5de5a245-ef10-47b1-adf3-a4fab7846379)
***
> ### Application Development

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

> ### StoryBoard


   ![Capture 2023-06-10 AM 12 43 35](https://github.com/ua1it/ARcircuit_Project/assets/31121701/6ae691e3-1f9a-410e-b3ff-c8163517e04e)

   AR View is applied in the Home Screen to distinguish between Detect and Base.    
   - Detect is to detect devices that exist
   - Base starts from scratch.
> ### Device Camera Operation

   Now, it is necessary to send the user's camera screen to the server to recognize the board or recognize the user's hand movements, and in this process, Viro Camera and the user Camera provide different Views and found that the frames are different. We couldn't drive both at the same time.

   Therefore, a method of controlling the web-linked screen by operating an opencv by linking a mobile phone camera to the web has been devised.

   The method was to control the cell phone on the web through scrcpy.

   ![Capture 2023-06-10 AM 12 48 16](https://github.com/ua1it/ARcircuit_Project/assets/31121701/b3d342ec-6afe-4d32-bc36-49fecf52f271)

   1. Camera navigates plane when app launches.
   2. Smile AR model appears when the user clicks on the screen after plane navigation
> ### Detection Operation

   When the user tries to detect the components using the camera the server gets a screenshot of the camera. And using best.pt that we trained, 
   detect the components and present the list.


***