# Basic Information  
A render pipeline is a collection of settings Unity uses to render objects.    
Unity’s Scriptable Render Pipeline (SRP) is a feature that allows you to control rendering via C# scripts.  
SRP is the technology that underpins the Universal Render Pipeline (URP), the render pipeline we are using for this project.  
Custom URP assets have one or more Forward Renderers. While the asset itself has general rendering settings, each Forward Renderer contains the pipeline itself. Every URP asset has a default Forward Renderer that controls general rendering, but each camera in the scene can select a Forward Renderer from the list in the URP asset to override the default.  
A Forward Renderer's pipeline is composed of Renderer Features. These are individual items in the pipeline that somehow modify how the scene is rendered. For example, the default Renderer Feature can override objects' materials.  
  
# Setting up a Custom Universal Render Pipeline
### 1. Install the Universal RP package  
Go to `Window -> Package Manager` to open the package manager.  
Click the drop-down box on the top left and select `All packages`.  
Find Universal RP in the list, and in the bottom right click `Install`.  
If the package is already installed, you may have to uninstall it and reinstall it to get custom render pipelines to work.  
### 2. Create a URP Asset  
In your project files, right click and select `Create -> Rendering -> Universal Render Pipeline -> Pipeline Asset (Forward Renderer)`.  
This will create both a Pipeline Asset and a Forward Renderer in your selected directory.  
### 3. Setting the project's renderer  
Go to `Edit -> Project Settings -> Graphics`.  
Drag your custom Pipeline Asset under `Scriptable Render Pipeline Settings`.
### 4. Modifying the renderer  
Select your forward renderer and view it in the inspector.  
To add renderer features, click the `Add Renderer Features` button at the bottom.

# Using Renderer Features
### Enabling & Disabling features
To enable or disable a renderer feature, click the check box to the left of its name in the Forward Renderer's inspector window.
### Changing renderer feature order  
To change the order that renderer features execute in, right click their box in the Forward Renderer's inspector window, and select `Move Up` or `Move Down`.  

# Blitting  
### Adding the Blit feature to the project  
The `Blit` renderer feature option is not a default feature. It is instead a scriptable renderer feature.  
The files for the `Blit` option can be found in this example project: https://github.com/Unity-Technologies/UniversalRenderingExamples/tree/master/Assets/Scripts/Runtime/RenderPasses  
Both `Blit.cs` and `BlitPass.cs` must be in the project for the option to appear in the forward renderer when the `Add Renderer Features` button is pressed.
The versions of the scripts currently in the project are modified to add additional features.
### Using the Blit feature  
Select your forward renderer and view it in the inspector.  
Click `Add Renderer Features` and select `Blit`.  
A new Renderer Feature should appear at the bottom of the inspector. Name it however you want.  
Open the `Settings` dropdown.  
Set `Event` to whatever you prefer (most vision effects work best if the blit pass is performed on `After Rendering Transparents`).  
In the `Blit Material` field, drag in a material that uses an image effect shader. This material will be passed the camera's output as its _MainTexture, and the material's output will replace the camera's. (Look into Blits for more details).  
Set `Blit Material Pass Index` to 0. (This is not very important, but is the way the example Unity scene is set up).  
If everything is set up correctly, you should see the effects of your Blit pass rendered.  


