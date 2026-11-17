# 3D modeling from reference images

[한국어](reference-image-modeling.ko.md)

Build the 3D model from the supplied reference images.

## UV layout

- Allocate more UV space to areas that need higher texel density for fine detail.
- Reduce UV space substantially for less visually important areas or areas that a gradient can represent adequately, even if they cover a large surface on the model.

## Textures and materials

- Use generated images as textures.
- Limit each final texture to 1024 pixels in width and 1024 pixels in height.
- When using multiple materials, assign textures per material as needed.
- Use only roughness and metallic for additional PBR maps. Omit normal maps.

## Final deliverable

Export the model as a GLB (`.glb`) file and package it in a downloadable ZIP (`.zip`) archive.
