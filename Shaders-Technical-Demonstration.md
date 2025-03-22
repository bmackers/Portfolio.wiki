# This is a demonstration of my capabilities as a Graphical Programmer using OpenGL and C++.


## Geometry Shaders for Normal Calculations

**Brief**

Geometry Shaders are used to edit the vertices between the vertex and fragment shader. This allows for the creation of additional vertices or a change in their nature. They also provide a higher degree of flexibility in what they can control due to them knowing the entire primitive shape that they are controlling. This however comes at a tradeoff for performance. 

By using the cross product derived from the vertex information of every vertex in a triangle primitive, one could find the normal of said primitive.

Furthermore, one can add per vertex normals using the central difference method by sampling the height map at an offset 4 times to get the Up, Right, Left and Down values needed to work out the central difference method. This is done in the Tessellation Evaluation Shader so that the normal can be applied to each vertex instead of in the geometry shader which only outputs primitive shapes.

![image](https://github.com/user-attachments/assets/1bb5d376-ec63-4ec5-b006-2bc5fd01459a)

![image](https://github.com/user-attachments/assets/529d40cd-f28f-4726-b99b-25fb6735219e)

This creates the above results. First being per face normals and second being per vertex normals with the Central Difference Method. 

## Particle System

**Brief**

Compute shaders allow for parallel processing through the use of the GPU. This in turn allows a developer to allocate processing for a large number of entities to the GPU instead of the CPU (which mainly runs in series). In this particular case, the program produces particles on GPU as well as manages their behavior on the GPU.

**Technical**

A compute shader is used to initialize 1000 particles into shader storage buffer object. The particles of defined by a struct. Each particle has a position, velocity and age. Each are initialized with random values. The random value is determined by the frame time at the point of setting the uniform as well as the index value of their invocation ID. This makes each one truly random.

![image](https://github.com/user-attachments/assets/a9c97aa5-8c9e-493d-b838-4095d86ca3ed)
![image](https://github.com/user-attachments/assets/99a4afe2-25e1-4053-ae41-ce60bc97a138)

As seen above, this process takes 18.432 microseconds on the GPU. This time is reduced by reducing the number of particles.

This is then read into the Vertex Array Object and sent through the following pipeline: 

**Vertex Shader: Takes in position information of particle and passes it on ->**
**Geometry Shader: Constructs particle shape much like billboard ->**
**Fragment Shader: Draws shape to screen**

Every time the particles are updated, the vertex array is readjusted. A compute shader is also used to update the particles. Each particle is checked whether it is alive If it is not, then it is reset back to origin point with random values. Otherwise, a simple SUVAT is used to determine the new position and new velocity.

![image](https://github.com/user-attachments/assets/a6066f68-a2e9-4516-bd6d-32a54dbab0e5)
![image](https://github.com/user-attachments/assets/e0851489-d06d-44a4-91fc-69a02d453ba8)

As seen above, the updating of the particles takes less time than the initiation. However, this is only when all the particles are living. When particles are having to be reset, the process takes longer, as depicted below.

![image](https://github.com/user-attachments/assets/41c3e765-0f0e-4c43-989f-fce0ce73cce2)
![image](https://github.com/user-attachments/assets/8c0cb3ee-d0e2-4ee0-8877-fe0efb6be1b5)

![image](https://github.com/user-attachments/assets/64bb0bc8-20be-4247-a03b-a9a2da0cb64b)

## Terrain

**Pipeline for Terrain:**

Vertex Shader -> Tessellation Control Shader -> Tessellation Evaluation Shader -> 
Geometry Shader -> Fragment Shader

**Brief**

Height maps are textures that are sampled in order to be used in a shader which changes the vertex positions of a given primitive.

**Implementing a height map**

In order to create a terrain like feature in a scene using a height map, one first has to start with the image such as the one seen below:

![image](https://github.com/user-attachments/assets/4cdfddbb-c42f-4168-9615-4139a37051f5)

This texture is then sent into the tessellation evaluation shader as a uniform. Before this however, lies the tessellation control shader. Within this shader is the tessellation level calculations. This basically adds or removes control points (points on a patch, which is a polynomial surface, that are used for manipulation of polygons) based on the tessellation level. 

Current implementation of tessellation level involves a combination of the step method and exponential method. The first step will have the tessellation at a constant 100. Then as you get further away it uses an exponential equation that I designed to create a barely noticeable change in level. The equation is explained in the images below.

![image](https://github.com/user-attachments/assets/312ed79c-4776-45e1-ac9e-904a376f7806)

![image](https://github.com/user-attachments/assets/453c8ac4-d357-4164-aa4e-24c89c9b84dc)

Following this, once the camera gets even further a second, less giving, exponential equation is used.

![image](https://github.com/user-attachments/assets/b1cb78ef-77ec-4097-9361-a42003bd711a)

![image](https://github.com/user-attachments/assets/15ab9dfe-e74b-40fb-827b-d74ab2baabdf)
![image](https://github.com/bmackers/Portfolio/assets/94027018/33022f91-ea89-4214-9d7a-817f67751dff)

The above image shows a wireframe of this effect. 

The tessellation level is then passed into an internal primitive generator which adds additional primitive shapes to the primitive shape. Following that it passes along the coordinates to the tessellation evaluation shader.
The tessellation evaluation shader needs to output a single vertex. Therefore, the set of points that were sent in need to be interpolated between. Within the main function, the points in world space are interpolated to create a single point as well as the UV coordinates of said points. 

**Noise**

With the basis of a height map being used to generate a terrain, it can now be expanded upon through the use of noise. Different noise algorithms can be put into compute shaders in order to output an image based on the inputted variables such as: 

* Frequency 
* Amplitude 
* Octaves 
* Scale 
* Persistence
* Lacunarity

These variables in conjunction are used in the algorithms that produced the results below.

**Fractal Brownian Motion**

![image](https://github.com/user-attachments/assets/aae6fd06-e909-477d-a602-133192bf2302)

The above image is the output of the application’s Fractal Brownian Motion noise function

**Rigid Fractal Brownian Motion**

![image](https://github.com/user-attachments/assets/95b46123-8a8a-4b8a-988d-a5a2e8a28152)

The above image is the output of the application’s Rigid Fractal Brownian Motion noise function.

**Turbulent Multi Fractal Noise**

![image](https://github.com/user-attachments/assets/7916ab64-dc74-4ff8-9ae0-7fbcfe56521e)

The above image is the output of the application’s Turbulent Multi Fractal Noise function.

![image](https://github.com/bmackers/Portfolio/assets/94027018/3f8f651d-48e2-419c-9642-f8b83ba965cb)

The above and below uses Fractal Brownian Motion as seen in the height map sampled terrain. 

![image](https://github.com/bmackers/Portfolio/assets/94027018/231eda9a-fb15-4605-8868-93a0def6d152)

![image](https://github.com/bmackers/Portfolio/assets/94027018/ea087375-f867-4e0f-af4c-72e080bd4587)

This above instance uses Turbulent Multi Fractal Noise. As well as this it is using per vertex normals versus the below which is using per face normals.

![image](https://github.com/bmackers/Portfolio/assets/94027018/10d150a7-df57-45da-a7ca-02c94294e707)







