The sole purpose of this project is learning DirectX 11 api. [Practical Rendering and Computation with Direct3D 11](https://www.amazon.com/Practical-Rendering-Computation-Direct3D-11/dp/1568817207/ref=tmm_hrd_swatch_0?_encoding=UTF8&qid=&sr=) book is used as the main source of knowledge. The second part of the book is composed of various rendering techniques and examples. Some of these examples will be implemented in the project (from very basic up to some advanced techniques). The implementation process follows the structure of the book.

* [Chapter 8. Mesh Rendering](#chapter-8-mesh-rendering)
* [Chapter 9. Dynamic Tessellation](#chapter-9-dynamic-tessellation)
* [Chapter 10. Image Processing](#chapter-10-image-processing)
* It seems like I am not going to implement the rest of the examples from the book. The main 
reason is that I got confident enough with dx11 and want to implement more advanced techniques by myself.

## Chapter 8. Mesh Rendering
- [Static mesh rendering](#static-mesh-rendering)
- [Vertex skinning](#vertex-skinning)
- [Displacement mapping](#displacement-mapping)

### Static mesh rendering
[ ![static_mesh_example](https://cloud.githubusercontent.com/assets/10673999/20767969/36eb9dee-b74d-11e6-9758-c150ec34178c.png) ](https://cloud.githubusercontent.com/assets/10673999/20767957/3101eab4-b74d-11e6-84da-9e771f249076.png)

The example is pretty simple but it is a good point to start implementing more sophisticated techniques. There are a cube and directional light source on the scene. 

The main goals are: 
* Initialize DirectX device, context and swap chain. 
* Load geometry and texture data and upload the data into the GPU. 
* Load and compile vertex and pixel shaders. 
* Set up the pipeline and draw the scene.

### Vertex skinning
| [ ![vertex_skinning_example_01](https://cloud.githubusercontent.com/assets/10673999/20768279/60988246-b74e-11e6-81b7-d3feb6f39715.png) ](https://cloud.githubusercontent.com/assets/10673999/20768277/5e277008-b74e-11e6-9225-36905d560e79.png) | [ ![vertex_skinning_example_02](https://cloud.githubusercontent.com/assets/10673999/20768284/652349c2-b74e-11e6-8352-2928067ec09a.png) ](https://cloud.githubusercontent.com/assets/10673999/20768282/627a0da0-b74e-11e6-983b-37c4fc696961.png) | [ ![vertex_skinning_example_03](https://cloud.githubusercontent.com/assets/10673999/20768292/68a5016c-b74e-11e6-88a2-c25ac69fbd28.png) ](https://cloud.githubusercontent.com/assets/10673999/20768289/6708d9b4-b74e-11e6-9e7d-9014c9d99fd3.png) |
| --- | --- | --- |

The example uses famous `Bob Lamp` model which has 1 animation. Also there is a directional light source on the scene. 

Vertices of such animated model has the following format: position, normal, texture coordinates, 4 bone indices and 4 bone weights. Vertex shader gets appropriate bones' matrices from `StructuredBuffer<float4x4>` by bone indices and uses bone weights to interpolate the outcome vertex position. 

Actually the vertex shader is pretty simple. The main challenge is to load a model with its animations, compose vertex data (including bone indices and weights) and implement animation algorithm which computes bone matrices for each frame preserving bone hierarchy.

### Displacement mapping
| [ ![displacement_mapping_wireframe](https://cloud.githubusercontent.com/assets/10673999/20767561/c7331a1e-b74b-11e6-8d7d-22fffa1af186.png) ](https://cloud.githubusercontent.com/assets/10673999/20767560/c3d1e652-b74b-11e6-9d21-3473bd44f7d1.png) | [ ![displacement_mapping_solid](https://cloud.githubusercontent.com/assets/10673999/20767575/d81e7e0e-b74b-11e6-9379-d9baf36bbbed.png) ](https://cloud.githubusercontent.com/assets/10673999/20767564/ce62361c-b74b-11e6-901e-de3b55830aa6.png) |
| --- | --- |

The original example from the book processes an animated mesh. Vertex shader does vertex skinning and then tessellation shaders tessellate skinned vertices (control points). The implementation skips vertex skinning part (see [previous example](#vertex-skinning)).
There are no vertex and index buffers. Vertex shader creates 2 triangles which form a quad and passes 2 patches (3 control points each) to the hull shader. Hull shader conveys control points’ attributes and selects the maximum inner/outer tessellation factors. There are no any smart LOD-based decisions made (naive implementation). Domain shader gets patches, samples the displacement map and emits new vertices. In addition a normal map is used to lit the displaced surface properly.

## Chapter 9. Dynamic Tessellation
- [Terrain tessellation](#terrain-tessellation)
- [Terrain tessellation with complanarity factor](#terrain-tessellation-with-complanarity-factor)

### Terrain tessellation
| [ ![terrain_tessellation_00](https://cloud.githubusercontent.com/assets/10673999/23546193/8a1bceac-000f-11e7-9f41-5bdc8cf56c31.png) ](https://cloud.githubusercontent.com/assets/10673999/23546189/870a7056-000f-11e7-81a9-e8872477623c.png) | [ ![terrain_tessellation_01](https://cloud.githubusercontent.com/assets/10673999/23546205/910121e0-000f-11e7-9362-c6a6a6fbd0f5.png) ](https://cloud.githubusercontent.com/assets/10673999/23546199/8c5baf2a-000f-11e7-8afb-473b6fe69f1b.png) |
| --- | --- |

The terrain geometry is represented by a flat grid on the XZ plane in 3D space.
The majority of the work is been done in the hull shader constant function, which determines the LOD for the current patch (a cell of the terrain grid), using the patch being rendered, as well as its four immediate neighbors. The main hull shader acts as a simple pass-through of the four corner vertices for the current patch. The domain shader takes the tessellated locations and generates the actual terrain geometry that will finally be rasterized.

### Terrain Tessellation With Complanarity Factor
| [ ![compute_complanarity_camera_dist_only](https://cloud.githubusercontent.com/assets/10673999/23708342/aa4be41c-0426-11e7-9c96-fe225e57fa6f.png) ](https://cloud.githubusercontent.com/assets/10673999/23708354/b12b5074-0426-11e7-8a95-702815a2cd2c.png) | [ ![compute_complanarity_with_deviation](https://cloud.githubusercontent.com/assets/10673999/23708360/b4918404-0426-11e7-81ee-5042a807ca0b.png) ](https://cloud.githubusercontent.com/assets/10673999/23708362/b685bece-0426-11e7-8188-675a291fec7e.png) | [ ![compute_complanarity_displacement](https://cloud.githubusercontent.com/assets/10673999/23708365/b81661f8-0426-11e7-9dd8-61221f756913.png) ](https://cloud.githubusercontent.com/assets/10673999/23708370/ba327878-0426-11e7-99e8-520eebfc03ec.png)
| --- | --- | --- |

![displacement_map](https://cloud.githubusercontent.com/assets/10673999/23708597/84b65e02-0427-11e7-8da4-71dde6c24133.png)

The example is an enhanced version of the [terrain tessellation example](#terrain-tessellation). The main idea is that the the camera distance value is not a completely reliable measure of the tessellation. Some patches have to be heavily tessellated due to their geometry complexity. To estimate the geometry complexity for each patch we can compute some kind of smoothness factor of the patch. This computation step is done once by a compute shader. The shader takes the height map as its input and outputs the resulting 2D texture which contains smoothness(coplanarity) values for each patch. These values are used by the hull shader’s constant function to compute the tessellation factors.

## Chapter 10. Image Processing
- [Gaussian filter](#gaussian-filter)
- [Bilateral filter](#bilateral-filter)

### Gaussian filter
[ ![gaussian_filter_00](https://cloud.githubusercontent.com/assets/10673999/23822121/a9596282-0656-11e7-93b5-2aecc252f6e7.png) ](https://cloud.githubusercontent.com/assets/10673999/23822122/ac9a59ec-0656-11e7-9346-8921f5e2d028.png)

The example implements a compute shader which takes an input image and filters it using the **gaussian filter**. The gaussian filter is a separable filter which is exploited in the example. First the input image is filtered horizontally and then vertically. The input texture sampling direction is controlled in the compute shader by the `g_offset_dir` parameter.

### Bilateral filter
[ ![bilateral_filter_00](https://cloud.githubusercontent.com/assets/10673999/23823520/5006389e-0675-11e7-8fec-87db347e350d.png) ](https://cloud.githubusercontent.com/assets/10673999/23823521/5333a3d0-0675-11e7-9e00-a78db69a1863.png)

The example implements a compute shader which takes an input image and filters it using the **bilateral filter**. The *bilateral filter* is not a separable filter which means it's not mathematically correct to use the two pass approach from the [gaussian filter example](#gaussian-filter). However, in many cases it is still ok to use a separable implementation which is done in the example.