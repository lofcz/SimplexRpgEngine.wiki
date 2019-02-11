<p align="center">
  <img src="http://stagl.cz/imageHosting/simplex/shaders.png"/>
</p>

Shaders are tiny programs executed on gpu before rendering final image to the screen. Shader program is divided into two parts - **fragment** and **vertex**. Fragment shader can manipulate only RGBA values of each pixel from the input image, while vertex is used to manipulate coordinates both in 2D and 3D world. In Simplex, shaders are written in **HLSL** - a high level shader programming language, lowest supported version is DX9, highest DX12. 

- [shader_set](https://github.com/lofcz/SimplexRpgEngine/wiki/shader_set)
- [shader_reset](https://github.com/lofcz/SimplexRpgEngine/wiki/shader_reset)
- [shader_set_uniform_float](https://github.com/lofcz/SimplexRpgEngine/wiki/shader_set_uniform_float)
- [shader_get](https://github.com/lofcz/SimplexRpgEngine/wiki/shader_get)
