# This is a demonstration of my capabilities as a Graphical Programmer using OpenGL and C++.



![image](https://github.com/bmackers/Portfolio/assets/94027018/ea555d1c-e547-4aa6-82f8-758707975bbf)

Above is a dynamic particle system that utilises compute shaders run on the GPU. A geometry shader is used in the rendering pipeline so that only a single coordinate is required from the compute shaders for drawing.

![image](https://github.com/bmackers/Portfolio/assets/94027018/3f8f651d-48e2-419c-9642-f8b83ba965cb)

The above example uses compute shaders and tessellation shaders to create procedural terrain through the use of noise generation done within the compute shader. The above and below uses Fractal Brownian Motion. 

![image](https://github.com/bmackers/Portfolio/assets/94027018/231eda9a-fb15-4605-8868-93a0def6d152)

![image](https://github.com/bmackers/Portfolio/assets/94027018/ea087375-f867-4e0f-af4c-72e080bd4587)

This instance uses Turbulent Multi Fractal Noise. As well as this it is using per vertex normals versus the below which is using per face normals.
![image](https://github.com/bmackers/Portfolio/assets/94027018/10d150a7-df57-45da-a7ca-02c94294e707)


Moreover, as can be seen in the wireframe example below, I have created an algorithm within the tessellation shader that determines the detail of the terrain depending on distance, effectively reducing performance costs by reducing the amount of vertices drawn from afar. This uses a mixture between a step and exponential approach to create a smooth transitionary effect.
![image](https://github.com/bmackers/Portfolio/assets/94027018/33022f91-ea89-4214-9d7a-817f67751dff)



