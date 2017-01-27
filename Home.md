
## Wanna implement
1. lighting.
	- [Layered Car Paint Shader](http://www.chrisoat.com/papers/Oat-Tatarchuk-Isidoro-Layered_Car_Paint_Shader_Print.pdf)
	- physically based lighting
		- Walter GGX https://www.cs.cornell.edu/~srm/publications/EGSR07-btdf.pdf
		- https://readyatdawn.sharefile.com/share?#/view/s9dc3fcc9c7b4a118
		- the PBR book (Oren Nauar, Torrence, Anisotropic). & mitsuba-renderer.
		- Half-vector-based BRDFs vs Reflection-vectorbased BRDFs. (Akenine-Moller)
		- https://en.wikipedia.org/wiki/List_of_common_shading_algorithms
	- image-based lighting
	- spherical harmonics
	- Volumetric Lighting
	- global illumination lighting solutions. 3D textures.
	- Area light https://eheitzresearch.wordpress.com/415-2/
2. Shadows
	- shadow volume. geometry shader outputs silhouette. rasterizer writes to stencil buffer.
3. Light Scattering (GPU Pro 5)
	http://www.scratchapixel.com/lessons/procedural-generation-virtual-worlds/simulating-sky
4. Reflection
	- Screen space reflection
	- Environment mapping (buddha)
5. Hair
	- http://benedikt-bitterli.me/pchfm/ (http://pbrt.org/hair.pdf)
6. SSAO 
	- Horizon-Base Ambient Occlusion +
	- triangle sample kernel in textur space. orient it in the same hemisphere with a texel's normal.
7. AA
	- FXAA, MSAA, MLAA, SMAA
	- https://software.intel.com/en-us/articles/adaptive-screen-space-ambient-occlusion
8. Cubemap
9. Terrain
10. point sprites
	- particle system. Depth test also writes particle sprites into stream output.
	Later, material pass uses stream output buffer as it's input, to render particles.

## TODO
0. main loop. pump_sys_messages is an update routine as well. move into the update loop.
1. Static_vertex_spec owns 2 Static_buffers
2. Static_vertex_spec default ctor
3. profile: memory, perf (VS profiler, anything else)
4. try to move Win_app::run iplemtation into Application. You will need _mouse, _window, _rnd_ctx, pump_sys_messages
5. Sampler_config holds opengl value. Rename it to Sampler_params. Sampler_config should own {Min/Max}_filter, Wrap_mode values.
6. Tangent space debugging. Draw tangent space for each vertex. Also draw the final normal exctracted from normal-map
7. By_line_iterator unittest: start reading file with it0, move the iterator to it1 and finish reading the file.
8. os messages(events)
	- Fix mouse camera rotation. It's too sloppy.
	- mouse wheel
	- keyboard
	- fullscreen (F11), max/min window
	https://github.com/powervr-graphics/Native_SDK/blob/4.1/Framework/PVRShell/OS/Windows/ShellOS.cpp
9. cg/rnd/utility/filter.h
	- Compute kernel and pass it to Filter_shader_program. There shoudl be only one shader that takes kernel as uniform array.
	- Gaussian kernel. Sharp/mid/soft peak
10. math
	- Plane <n, d>
	- Rect_3d
	- Frustum owns planes. view_space_{near/far/left/right}_plane(), view_space_{near/far/left/right}_rect_3d()
	- float{2/3/4} to float[2/3/4] array
11. Data_bundle_loader. feed it with filenames and call load. Data_bundle_loader will use several threads to load all the data in parallel.
	Returns future with Data_bundle.
	For each requested data element the bundle has the element or an exception.
	Each thread pulls the next filename when it's done with its current job.
12. Deferred_lighting_renderer viewpoint rotation is broken if viewpoint's target is not float3::zero. 
	Possible fix. Oy rotation axis must take target's position into account.
13. delete copy/move assignment operator where needed.
14. Mark struct/class final if it's not meant to be inherited. e.g. float{2/3/4}
15. set_uniform overload funcs instead of function template specs. (set_uniform_array too if it's possible)
16. deferred_lighting_renderer specular term is visible at the opposite side of the teapot
17. Models
	- crytek sponza 
	- light house
18. init.cmd
	- Fix Release mode when Assimp crew fixes it. (linker input bin_release_libs/.lib) 
	- See Assimp & MS switches [link](http://www.assimp.org/lib_html/install.html).

