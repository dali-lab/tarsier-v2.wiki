# Setting up Headset Fade
In the project assets, make sure you have a material using the `Anivision/Fade` shader. (Currently, this material is under `Assets/Materials/Vision
/Blit`.  
In the Forward Renderer, make sure there is a Blit Renderer Feature with the fade material set as the Blit material.  
Whenever you create an instance of the `HeadsetFade` script, drag the fade material into the `Fade Blit Material` parameter.  
  
# Using Headset Fade
To start a fade, call the `StartFade` function from any script.  
Similarly, to start an unfade, call the `StartUnfade` function.  
The fade script also has several events that other scripts can subscribe to:  
1. `OnFadeStart`: This event is triggered whenever a fade begins.  
2. `OnFadeEnd`: This event is triggered whenever a fade ends.  
3. `OnUnfadeStart`: This event is triggered whenever an unfade begins.  
4. `OnUnfadeEnd`: This event is triggered whenever an unfade ends.  
  
One thing to keep in mind is that if multiple scripts refer to the same Headset Fade instance, any events they subscribe to will still be called even if a different script initiated the fade. In a script, to ensure that functions subscribed to a HeadsetFade event only trigger when the fade was started by the script, refer to a unique instance of HeadsetFade only referenced by the script.