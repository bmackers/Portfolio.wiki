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

## GPU and CPU Workload Balance

**Brief**

Compute shaders are a stage in the graphical pipeline that can be used to offload 
calculations onto the GPU. This is particularly useful for simulation of a multitude of entities, due to 
the parallel nature of how a GPU operates. 

**Serial vs Stream Processing**

In short, serial processing, which is done on the CPU, is when operations are performed one 
after each other, while parallel processing (performed on the GPU) is when operations are done in 
parallelism. 
CPUs were originally construed from the idea of First-In-First-Out, where processes were to 
be completed one after each other. This was evident in the first microprocessor, 
Intel 4004, that was released in 1971. However, CPUs did not stay this way. 
Simultaneous multithreading became a staple in the industry since it first apparated in 1968. The concept of this, is to divide up the work that the CPU needs to do onto multiple threads 
and then have those threads operate simultaneously. This speeds up performance, but also results in 
some precarious precautionary measures. For instance, threads are not always able to communicate 
with each other. This means that algorithms that have been designed purely in mind for single 
threaded processing would most likely not be compatible straight away with multithreaded 
approaches. This results in a programmer’s need to sync up the data at various 
points. Rudimentarily telling the program to wait until all threads are finished. Before the 
introduction of Nvidia’s CUDA in 2006, engineers were trying to find methods that would allow for an 
even greater level of multithreaded processing.  This resulted in Intel introducing Hyperthreading in 
2002 which is where they split up a singular core of a CPU into 2 virtual cores that operate by 
themselves. This however did not reach the same heights as a GPU’s processing 
abilities would soon provide. 
Furthermore ,while graphics cards, in some form, have been around since 1976 ,when the 
RCA’s Pixie video chip was released, it was not until the release of Nvida’s CUDA in 
2006 that the parrel nature of graphical processing units could be used for anything other than 
displaying imagery to a screen. This was later expanded on to create compute 
shaders that are used for things such as simulation. 

**Current Approach to Entity Simulation**

Currently, all operations for Entity simulation are done on the CPU. A spawner class is used to 
instantiate a given number of Entities. The constructor then runs a for loop that adds the number of 
entities to a vector. Then in the update function of the spawner, every entity is iterated through in a 
for loop and each entity’s update function gets called. This runs the state machine of the Entity. The 
state machine is outlined below:  

![image](https://github.com/user-attachments/assets/4d37f698-19d6-4c61-bfad-5069e388887c)

**Current Performance(Entity Amount: 1000):**

![image](https://github.com/user-attachments/assets/0a21fd60-d0ef-4d47-8ba0-36ed7fd02af1)

RenderDoc places the Frame Time at around 33ms on average with an average FPS of 29 when all entities are in view.

**Method:** Compute Shaders for Simulation

**Aim:** Utilize parallelism of GPU to instantiate and update all entities in the scene

**Process:**
1. Create initialization compute shader that takes in a SSBO containing a struct that represents a singular entity.
2. Have the initialization compute shader randomize the position and rotation of the Entity and store it in the SSBO.
3. Create update compute shader that takes in the entity struct SSBO.
4. Move current state machine into update compute shader.
5. Draw the entities to screen.

![image](https://github.com/user-attachments/assets/62c88e8a-4aac-45bd-83fd-f884976d61c7)

In this first iteration of the above method, there is already noticeable improvement when rendering the 1000 entities. 

![image](https://github.com/user-attachments/assets/cdad68c2-e770-45b2-a39c-812be31727c3)
![image](https://github.com/user-attachments/assets/0d264671-2727-470a-b5f2-fa26fc0fbf19)

As seen from the above data captured in RenderDoc, the updating of the entities now only takes 18 microseconds instead of the 985 000 microseconds it was taking on the CPU. Frame time is also down by 9ms on average with a improvement of around 12 frames per second.

**Entities on CPU**

![image](https://github.com/user-attachments/assets/6a0aa45d-31bf-4f71-ad5a-f68e9155be28)

**Entities on GPU**

![image](https://github.com/user-attachments/assets/f7005948-ec85-4856-b2d5-114b59d634e3)

Although the improvement in performance is welcome, it is not nearly great enough. Noticeably a large portion of the processing is going into retrieving the model matrix using the functions that was aquired for the frustrum culling section. This is due to the unneccery calculations going into the local position of the model matrix. The next iteration shall make the model matrix public.
This also brings attention to the methodology used for getting the position in the game object class. The current implementation uses a glm function to decompose the model matrix every time the position is required. This is completely unneccerary. To rectify this, the positional value shall now be retrieved from the last column of the model matrix.

![image](https://github.com/user-attachments/assets/53d8b3db-cef6-4c13-8c8f-7e74ed8398c7)

This has successfully brought the proccessing time down to just 338ms. There is still quite a high processing time on the draw function. This however ,when followed, leads to an external call which is addressed in instanced rendering. FPS and frame time has also improved substantionally as demonstrated in the screen shot taken of the program running in RenderDoc.

![image](https://github.com/user-attachments/assets/f2f18092-d431-4445-ae6f-7fa6a68b7d07)

This can be furthermore optimised by looking at how position is being set. Currently the implementation has the program running the glm translation value. If one were to rather set the new position as a absolute value, even more processing power can be saved.

![image](https://github.com/user-attachments/assets/bfd1fd7a-4638-46fe-84e3-546fe78d2614)

This has brought the setPosition function down to just 29ms from 338ms. With a fps boost of roughly 12 fps as seen below. Removing these unncessery calculations are essential due to the fact that most of them are being done in the compute shader already.

![image](https://github.com/user-attachments/assets/0da9ed06-d3d4-4580-9208-b3e07ce10cc9)

**GPU:**

![image](https://github.com/user-attachments/assets/a7535504-fc93-4cc2-abc4-2f02467325d2)


**CPU**

![image](https://github.com/user-attachments/assets/08fa2474-8ab1-4392-a6e3-e2d3357662bd)

The above two tables demonstrate the effectiveness of having a compute shader run the AI for a multitude of entities versus having them run on the CPU.

Now for a closer look at the performance of the compute shader. Renderdoc still shows that the compute shader is taking 18.432 microseconds to complete. A major draw in performance could potentially come from the reading and writing to the SSBO. 

The current data being sent in is as below.

![image](https://github.com/user-attachments/assets/8a364257-80ba-4c0f-8bca-9b709a2a1962)

Currently, with there being only 2 states, having an entire vec4 to track two singular values is redundant. There are two current solutions to solve this. 
1. Change them into 2 bools.
2. Use the padding numbers in Position and GoalDestination to instead track the states.

**Method 1:**

Method 1 would have a struct that looks like the following:

![image](https://github.com/user-attachments/assets/3e964218-c240-4d19-9dca-ad3cf297f7ec)

This however would not work due to the layout specifier for how the computer must read the SSBO. The current one being std430 instead of std140. 

![image](https://github.com/user-attachments/assets/074f5222-321b-4cb0-bbfb-298130ba3144)

Using layout 140 is counter intuitive to the point of this project and just adding 2 bools creates misallignement in the struct. Therefore padding surely must be added manually to the struct. This however is not the case. By changing the position and goal destination variable to a vec3, one can then add a bool after each of them to keep the format intact. Through the use of this method, the duration has been taken down by 1.024 microseconds, as depicted below.

![image](https://github.com/user-attachments/assets/c3a2e1c2-5865-41df-86b3-f164140d5e70)

**vs**

![image](https://github.com/user-attachments/assets/4e1eb30c-dc02-441e-8af6-5457c9fbeb09)

**Method 2:**

Method 2 involves taking the w component of Position ,and using it for the Move state, and taking the w component of GoalDestination for the new direction state. Then placing them in the nesscery locations. In doing this method, the GPU duration for the compute shader has been taken down by 1.024 microseconds, as seen below.

![image](https://github.com/user-attachments/assets/566785f7-0d82-487c-8cec-1810c9f3d5ce)

**vs**

![image](https://github.com/user-attachments/assets/920decbb-ca4a-42f1-84de-5cd6ec378310)

**Results**

With the results in performance gains being identical between the two methods, it is evident that the definition of multiple variables within a struct has no impact on read/write performance ,but rather the size of the variables being put in does. This speaks to the manner of how the data is being read. Regardless Method 1 is still superior as the code is much more legibile than method 2, even though the performance results are the same.
Furthermore this led to how frustrum culling on the GPU was implemented. By having frustrum culling reside in this compute shader, significant performance was gained as there was no need to create and run another compute shader every frame as well as read and write to an extra SSBO. 

**Conclusion:**

Utilizing the parallelism of the GPU undoubtably contributes to vast performance boost for this many entities, however it is important to take note of the calculations that are being done with the data as it is entering and exiting the SSBO. Removal of these redundant calculations sped up performance significantly. 

Furthermore, the read and write to the SSBO is shown to impact performance as well. Therefore, packing the SSBO as tightly as possible is essential. It has been demonstrated that this can be done without reducing the legibility of the code.

