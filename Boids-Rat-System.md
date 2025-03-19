# Created a rats simulation system that utilised a Boids algorithm running on compute shaders.

https://github.com/bmackers/Portfolio/assets/94027018/5a6fa8ad-fc38-4423-8d25-4856c28f99e1

By making use of the SIMD structure of a GPU, we are able to successfully submit many data points that all need to have a specific instruction carried out. This is especially useful when it comes to the rasterization of many pixels on screen or ,in the case of this demonstration, the simulation of many entities. By making use of compute shaders, which live outside of the render pipeline, we can submit our own data that is irrelevant to the visual data being processed. 