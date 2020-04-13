RayTracing wiki

Reflexion and refraction:
[[images/cool_refraction_2.png]]

Multiple recursive reflexions:
[[images/9spheres.png]]

Various geometries:
[[images/testScene_refraction.png]]

Infinite reflexions:
[[images/infinite_reflexion.png]]

Refraction in transparent media:
[[images/glass_straw.png]]

Colored light:
[[images/glass_stray_colored.png]]

Inclusion of .stl meshes:
[[images/atalante_thighs_better_reflexion.png]]

Procedural texturing:
[[images/checkerboard1.png]]

[[images/checkerboard3.png]]

Influence of refractive index:
[[images/refraction_index_1.1_1.2_1.3_1.4_1.5.png]]

Inclusion of .bmp images as textures:
[[images/got.png]]

Shadow intensity function of distance traveled in medium:
[[images/transparentShadow.png]]

Mesh can be transparent:
[[images/mesh_checker_transparent.png]]

Accelerated mesh rendering with tight bounding polyhedron. Self-shadowing, reflexions and self-reflexions are functionnal on meshes:
[[images/mesh_checker.png]]
[[images/mesh_checker_polyhedrons.png]]

Use of a hierarchy of bounding volumes (HBV) to accelerate triangle intersection research.
The following images illustrate the aspect of the different levels of recursion of HBV and we provide indicative rendering durations associated with each.

level 0
preprocessingTime:           0.071[s]
simplified render time:      0.772[s]
render time:              1117.981[s]
[[images/HBV/0.png]]

level 1
preprocessingTime:           0.253[s]
simplified render time:      1.344[s]
render time:               425.681[s]
[[images/HBV/1.png]]

level 2
preprocessingTime:           0.459[s]
simplified render time:      1.183[s]
render time:               147.661[s]
[[images/HBV/2.png]]

level 3
preprocessingTime:           0.724[s]
simplified render time:      1.510[s]
render time:                54.866[s]
[[images/HBV/3.png]]

level 4
preprocessingTime:           1.049[s]
simplified render time:      2.122[s]
render time:                24.378[s]
[[images/HBV/4.png]]

level 5
preprocessingTime:           1.653[s]
simplified render time:      2.887[s]
render time:                17.395[s]
[[images/HBV/5.png]]

level 6
preprocessingTime:           3.169[s]
simplified render time:      3.994[s]
render time:                19.363[s]
[[images/HBV/6.png]]

level 7
preprocessingTime:          10.289[s]
simplified render time:      6.527[s]
render time:                23.522[s]
[[images/HBV/7.png]]

Final render (the final render is the same with any HBV level)
[[images/HBV/render.png]]

Compatibility with .obj mesh files and vertex smoothing
[[images/monkey.png]]
[[images/monkey_transparent.png]]

Video Generation
[[images/monkeyLoop640.gif]]
