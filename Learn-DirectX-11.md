The sole purpose of this project is learning DirectX 11 api. [Practical Rendering and Computation with Direct3D 11](https://www.amazon.com/Practical-Rendering-Computation-Direct3D-11/dp/1568817207/ref=tmm_hrd_swatch_0?_encoding=UTF8&qid=&sr=) book is used as the main source of knowledge. The second part of the book is composed of various rendering techniques and examples. Most of these examples will be implemented in the project (from very basic up to some advanced techniques). The implementation process follows the structure of the book.

[Chapter 8. Mesh Rendering](#chapter-8-mesh-rendering)

##Chapter 8. Mesh Rendering
- [Static mesh rendering example](#static-mesh-rendering-example)
- [Vertex skinning](#vertex-skinning)

### Static mesh rendering example
[ ![static_mesh_example](https://cloud.githubusercontent.com/assets/10673999/20491926/04ff973e-b024-11e6-861f-bf29025522c7.png) ] (https://cloud.githubusercontent.com/assets/10673999/20491185/9f5b4d62-b021-11e6-8aa7-504a1caf35bc.png)

The example is pretty simple but it is a good point to start implementing more sophisticated techniques. There are a cube and directional light source on the scene. 

The main goals are: 
* Initialize DirectX device, context and swap chain. 
* Load geometry and texture data and upload the data into the GPU. 
* Load and compile vertex and pixel shaders. 
* Set up the pipeline and draw the scene.

### Vertex skinning