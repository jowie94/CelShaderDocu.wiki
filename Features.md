* Implemented as a Post Process Material
* Separated effects in two different materials: 
* Cel shader post process effect.
* Outline post process material.
* Object filtering. Select objects that will be post processed using the depth and the stencil buffer.
* Adjust shadow tones using a simple texture.
* Scene blending. Adjust the color blending between the scene with and without the effect to get a more realistic look, but keeping the toon style.