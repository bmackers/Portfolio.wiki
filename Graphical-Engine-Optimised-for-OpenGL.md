![image](https://github.com/bmackers/Portfolio/assets/94027018/f92dfcd3-5e8a-4646-8670-3cfa0ce12e44)

In this project I constructed a simple graphical engine using OpenGL. The goal was to be able to simulate multitudes of entities without it drastically impacting the frame rates. This was accomplished by using optimization techniques such as Frustrum Culling, GPU entity simulation, Process Culling, LOD's and Instanced Rendering.

Using the optimisations I was able to get the same performance as the base engine rendering 10 000 entities as for rendering 500 000 entities on the optimised engine.

## No Optimisations
https://github.com/user-attachments/assets/dfe8be4e-a229-4f5a-8b1a-09c09fb911ed

## Optimised
https://github.com/user-attachments/assets/b37e2a3f-3e73-4d18-a23f-6be2657f94c9

## Frustrum Culling
![image](https://github.com/user-attachments/assets/a4299210-ebd4-422f-8533-1af5c1710e5f)

**Brief**

Frustrum culling is the removal of any and all objects that lie out of sight of the camera. This means that only the things essential to the current view point are being drawn and thus performance is gained.

In order to determine if an object should be drawn or not there are a few things to consider:
* Definition of the camera frustrum
* Definition of the entities bounding box

**Defining the Camera’s Frustrum**

The shape of a frustrum is depicted in the image at the beginning of this chapter. In order to create a frustrum, a few variables need to be defined:
* Camera Position
* Aspect Ratio
* Field of View
* Distance from camera to Near Plane
* Distance from camera to Far Plane

These variables allow for the definition of the various planes that make up a frustrum. The current implementation contains the definition of the frustrum in a struct.

**Defining the entities bounding box**

A bounding box is a simplistic shape that is wrapped around a game object to perform simpler calculations for culling and even physics. Spheres are the fastest type of bounding box for calculations, however they are the least accurate at determining whether an object should be culled. However, for the purpose of this project, spheres shall be used due to their speedy calculations. 
![image](https://github.com/user-attachments/assets/2482f64f-4a82-46e6-aa74-4c26ea305acd)

As shown above, every entity will now have a sphere bounding volume attached to them.

**Determining if an entity is within the frustrum**

Using a signed distance function, it can be determined whether the entity is within the bounds of the camera frustrum. Running the centre point through a signed distance function that takes in the normal of the current plane being tested will return either a positive or negative distance value. Positive meaning the centre point is in front of the plane and vice versa. 



**Performance Before Frustrum Culling**

Looking at and away from Entities:

FPS: 112

Frame Time: 7ms


**Performance After Frustrum Culling**

Looking at Entities:

FPS: 84

Frame Time: 11ms


Looking away from Entities:

FPS: 374

Frame Time: 2ms



The large difference in performance between where the observer is looking in the scene can be seen in the GPU Duration times. This makes the framerate quite variable and thus having a way to lock the frame rate would make dips less noticeable in games. However, that is just a side note for how to achieve the maximum quality feel in a game.

The large difference in performance between where the observer is looking in the scene can be seen in the GPU Duration times. This makes the framerate quite variable and thus having a way to lock the frame rate would make dips less noticeable in games. However, that is just a side note for how to achieve the maximum quality feel in a game.

![image](https://github.com/user-attachments/assets/3111403d-b8da-41a0-a020-f34ad21e5733)

As shown above, the main contributors to the distillation of performance belongs to the functions getFrustrum and isOnFrustrum.

**getFrustrum**
This function creates the camera frustrum and is being called every time an entity needs to check if it needs to be culled. The new approach would have this function only return the camera frustrum and move the making of the frustrum to the update function of the camera. This way the maths is only done once per frame. This successfully brought the performance cost down as seen below.
![image](https://github.com/user-attachments/assets/3ec5d116-71c3-4dac-892e-0129e760056e)

**isOnFrustrum**
This one becomes a bit more complicated in the approach to optimise it. This is due to the fact that these are necessary calculations that need to take place for every single one of the entities. Therefore, the solution that will be attempted will be to move these calculations to a compute shader that takes in a group of entities and distributes the workload on the GPU. This will be done by making a passthrough before the entities reach the renderer.

Since there is already a compute shader that handles Entity Data for simulation, the frustrum culling will be added there. The camera frustrum planes will be passed as Vec4 uniforms. Uniforms are used instead of passing through the SSBO as these are constant values for iteration of the compute shader. Then a simplified version of the isOnFrustrum function is created that returns whether the signed distance between the entity and current plane being tested is greater than minus the radius. This is then passed back into the SSBO as a Boolean value and read on the CPU before the renderer is called to determine whether it is in the frustrum.



**Performance after Frustrum Culling on GPU:**

Looking at Entities:

FPS: 132

Frame Time: 7ms


Looking away from Entities:

FPS: 1688

Frame Time: 0.56ms



Performance on both fronts has had the desired effect. However, the performance when looking away from the entities has vastly improved as the CPU no longer needs to make any calculations for any of the frustrum checks. Therefore, offloading frustrum culling onto a GPU is practically essential to any optimised graphics engine.


**Conclusion**

Frustrum culling provides a much-needed performance boost through the negation of unneeded draw calls that are outside the bounds of the camera’s frustrum. Performance is even more exemplified when these calculations are moved to the GPU instead.

Extra lessons learnt during this section involves the process of caching results for calculations that are used often instead of redoing them every time they are needed.


## Instanced Rendering

**The Problem**

Many games want to be able to render as many things as they can in order to make their world feel livelier or look more impressive. However, when rendering this many objects it can take a toll on performance due to the various API calls. It would therefore be better to be able to batch together a group of things that are identical and have the API determine where to and how many to draw by just giving it a set of data.

**Brief**

Instanced rendering is when a singular set of geometry is drawn multiple times in a single draw call. Every instance can still have different variables that affect things such as their model matrix, in order for them to be at different locations/rotations/scale. Having multiple things be drawn with a singular draw call is monumentally essential to performance gain as API calls can be expensive.

![image](https://github.com/user-attachments/assets/f20ad50b-0666-4b89-b294-d01d4e992cb3)


**Current Implementation**

The current implementation has geometry (VAO) be submitted, per object, to a renderer that then runs through OpenGL shader code and eventually uses glDrawElements draw call. The goal would be to change this draw call to glDrawElementsInstanced which will also take a number of instances that should be drawn. 

**New Implementation**

![image](https://github.com/user-attachments/assets/5be96aa8-ca75-4cc8-82cd-79292d8f6459)

When passing in the matrix offsets as a vertex attribute a new function specific to instancing is used.  

![image](https://github.com/user-attachments/assets/71a290ab-67a9-4395-8094-bf7118e3f3e0)

This specifies that the vertex attribute at position 3 should only be updated once per instance of vertex shader. This allows for greater flexibility in the control of data being sent into the vertex shader which is pivotal for the ability to use instanced rendering. The data being sent in this new VBO is essentially an array of model matrix data whereas each item in the array is specific to a different instance of the object being drawn. More vertex attributes can be added such as the current model matrix array if one were to desire more flexibility in the instancing of each object.

After implementing this method, although the performance increased, there was quite a noticeable issue. A memory leak was evident. This was due to the fact that that the renderer was creating a new VBO in every instance instead of just updating the current one. The next implementation will solve this by having the spawner class create the VBO and pass it along the draw calls in game object, model and mesh.	

**Revised Implementation**

![image](https://github.com/user-attachments/assets/91d4f3ca-64b9-4f48-9a0d-4b3ef38a0a46)

With this new implementation, it can be seen that the external API call is staggeringly low in performance compared to before. 

![image](https://github.com/user-attachments/assets/6fad39db-9779-4301-b60e-0d0c41998199)

**With Instanced Rendering**

FPS: 1612

Frame Time: 0.62ms

**Without Instanced Rendering**

FPS: 182

Frame Time: 5ms

With instanced rendering the application can now comfortably have 1000 entities in the scene while maintaining over 1600fps. Various modifications have also now been made to make the other optimisation techniques compatible with instanced rendering.

Instanced rendering is by far the most effective technique that been implemented in this engine. It is essential that this kind of technology is implemented as a baseline feature in modern graphics engines. Having something like a resource manager that can be used to collect the data needed for a program and reuse where fit, then later in the rendering stage, use instanced rendering to render multiple of the same object if they have been declared as such, would greatly benefit performance. This would be something to consider for implementation in the current engine.

![image](https://github.com/user-attachments/assets/5992cc04-495f-40c1-a8cc-59c2a05649ac)

This graph depicts the difference in FPS between instanced rendering and normal draw calls at the respective entity amounts


