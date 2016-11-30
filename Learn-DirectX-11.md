The sole purpose of this project is learning DirectX 11 api. [Practical Rendering and Computation with Direct3D 11](https://www.amazon.com/Practical-Rendering-Computation-Direct3D-11/dp/1568817207/ref=tmm_hrd_swatch_0?_encoding=UTF8&qid=&sr=) book is used as the main source of knowledge. The second part of the book is composed of various rendering techniques and examples. Most of these examples will be implemented in the project (from very basic up to some advanced techniques). The implementation process follows the structure of the book.

[Chapter 8. Mesh Rendering](#chapter-8-mesh-rendering)

##Chapter 8. Mesh Rendering
- [Static mesh rendering](#static-mesh-rendering)
- [Vertex skinning](#vertex-skinning)
- [Displacement mapping](#displacement-mapping)

### Static mesh rendering
[ ![static_mesh_example](https://cloud.githubusercontent.com/assets/10673999/20491926/04ff973e-b024-11e6-861f-bf29025522c7.png) ] (https://cloud.githubusercontent.com/assets/10673999/20491185/9f5b4d62-b021-11e6-8aa7-504a1caf35bc.png)

The example is pretty simple but it is a good point to start implementing more sophisticated techniques. There are a cube and directional light source on the scene. 

The main goals are: 
* Initialize DirectX device, context and swap chain. 
* Load geometry and texture data and upload the data into the GPU. 
* Load and compile vertex and pixel shaders. 
* Set up the pipeline and draw the scene.

### Vertex skinning
| [ ![vertex_skinning_example_01](https://cloud.githubusercontent.com/assets/10673999/20681798/4684c61a-b5b6-11e6-9d08-117720665c02.png) ](https://cloud.githubusercontent.com/assets/10673999/20681716/d910e6c2-b5b5-11e6-9c33-c37779c69b52.png) | [ ![vertex_skinning_example_02](https://cloud.githubusercontent.com/assets/10673999/20681812/5681dd5a-b5b6-11e6-950e-c31d73b09c72.png) ](https://cloud.githubusercontent.com/assets/10673999/20681802/4a91d900-b5b6-11e6-9857-db0b7905ee17.png) | [ ![vertex_skinning_example_03](https://cloud.githubusercontent.com/assets/10673999/20681834/662dcb74-b5b6-11e6-84a7-9839fda2ff8f.png) ](https://cloud.githubusercontent.com/assets/10673999/20681823/5b3e3230-b5b6-11e6-80d9-a3d3161ca86e.png) |
| --- | --- | --- |
The example uses famous `Bob Lamp` model which has 1 animation. Also there is a directional light source on the scene. 

Vertices of such animated model has the following format: position, normal, texture coordinates, 4 bone indices and 4 bone weights. Vertex shader gets appropriate bones' matrices from `StructuredBuffer<float4x4>` by bone indices and uses bone weights to interpolate the outcome vertex position. 

Actually the vertex shader is pretty simple. The main challenge is to load a model with its animations, compose vertex data (including bone indices and weights) and implement animation algorithm which computes bone matrices for each frame preserving bone hierarchy.

### Displacement mapping
| [ ![displacement_mapping_wireframe](https://cloud.githubusercontent.com/assets/10673999/20767561/c7331a1e-b74b-11e6-8d7d-22fffa1af186.png) ](https://cloud.githubusercontent.com/assets/10673999/20767560/c3d1e652-b74b-11e6-9d21-3473bd44f7d1.png) | [ ![displacement_mapping_solid](https://cloud.githubusercontent.com/assets/10673999/20767575/d81e7e0e-b74b-11e6-9379-d9baf36bbbed.png) ](https://cloud.githubusercontent.com/assets/10673999/20767564/ce62361c-b74b-11e6-901e-de3b55830aa6.png) |
| --- | --- |