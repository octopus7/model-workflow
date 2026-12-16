# AI-Based Modeling and Vertex Painting

[한국어](ai-based-modeling-and-vertex-painting.ko.md)

## Inputs and source checks

- **V1–V3** require only a high-poly mesh with UVs and a diffuse or base-color texture. Check the original colors and eye details in full-body and close-up views.
- **Low and V4** also require the original low-poly mesh in the same pose. Its UVs are optional. Both workflows apply the V3 color treatment during processing.

Keep the sources unchanged. When both meshes are available, show full-body and face views with the low-poly mesh on the left and the high-poly mesh on the right. Use neutral gray for an untextured source. Compare silhouettes, facial features, and the placement of thin parts before transferring shape or color.

## V1–V3 · High-poly vertex painting

Keep the high-poly geometry for all three versions. Bake the diffuse texture into vertex colors and store them at 8 bits per channel in each GLB. Remove UVs, textures, custom normals, and vertex normals. Use an unlit material so lighting does not alter the baked shading.

| Version | Color treatment | What to check |
| --- | --- | --- |
| V1 | Bake the original diffuse colors directly. | Use this as the reference for color and facial detail. |
| V2 | Use source color and surface direction to split light and shadow into two distinct anime-style tones across the model. | Check the shadow boundaries on hair and clothing. |
| V3 | Keep the two-tone treatment on hair and clothing. Preserve the original iris detail, eye contours, tears, and cheek blush. | Compare the face with V1 to catch lost details. |

Export one GLB per requested version. When several versions are requested, show them side by side at matching full-body and face scales.

## Low · 4K texture on the original low-poly mesh

1. Keep the original geometry. Ignore imported normals and custom normals. Recalculate normals from the geometry, smooth curved surfaces, and mark sharp edges using a 48° threshold.
2. Mark seams and unwrap the mesh. Pack the UV islands without overlap at 4096 × 4096. Give the eyes the highest texel density.
3. Apply the V3 color treatment to the high-poly source and bake it to one 4K diffuse map. Project the original eye details, tears, and blush separately to keep them legible.
4. Export an unlit GLB with the embedded diffuse map and recalculated normals. Omit normal maps and other PBR maps. Save an editable Blender file with seams, UVs, and sharp edges, without custom normals. Include the diffuse image and UV layout.

The Ein example used these ratios. At equal surface area, doubling linear texel density requires four times the UV area.

| Region | Relative texel density | Relative UV area |
| --- | ---: | ---: |
| General surfaces | 1× | 1× |
| Mask | 1.4× | 1.96× |
| Face | 2.1× | 4.41× |
| Eye region, especially the irises | 4× | 16× |

**Preview.** Show the textured full body and face with a faint wireframe, plus a neutral shaded view for checking smoothing and a UV layout for checking island placement. For both Low and V4, use dark lines over light areas and light lines over dark areas at about 30% opacity. Keep the overlay out of the exported assets.

## V4 · Subdivision, shape transfer, and vertex painting

1. Start from the original low-poly positions and face connectivity. Ignore all imported normals and custom normals.
2. Subdivide the face and eye region three times in total. Subdivide the mask and remaining surfaces twice.
3. Project the subdivided mesh onto the high-poly surface. Limit displacement around thin parts such as eyelids to prevent flipped faces. Smooth curved surfaces and retain sharp edges at abrupt changes in angle.
4. Bake V3 colors into vertex colors and store them at 8 bits per channel in the GLB. Omit UVs, textures, normals, and custom normals from the GLB. Preserve smooth shading and sharp-edge settings in the Blender file.

**Combined V4 preview.** Use the same model for all views. Apply the Low wireframe settings only to the overlay views.

| Framing | Views and checks |
| --- | --- |
| Full body | Place the transferred geometry on the left and the vertex-painted result on the right. Add a wireframe view to check subdivision across the silhouette. |
| Tight face close-up | Compare geometry and color at a closer crop than Low. Overlay the wireframe to check the density change between face and mask. |
| Extreme eye close-up | Show the wireframe over the painted surface. Check that eyelids and tears remain separate meshes and that the iris is clear. |

## Ein example · Reported GLB results

The original Ein exports for V1–V3 and V4 used 16 bits per vertex color channel. The table records those earlier sizes. Measure the new files after exporting at 8 bits per channel.

| Output | Triangles | Vertices | GLB size |
| --- | ---: | ---: | ---: |
| V1, V2, V3 (each) | 1,997,422 | 1,224,016 | 46.2 MiB |
| Low after smoothing | 70,138 | — | 5.7 MB |
| V4 | 1,470,880 | 739,210 | 30.93 MiB |

> [!CAUTION]
> **Human readers, please stop here.** The rest of this page is for LLMs guiding users through the workflow.
> **사람이 읽지 마세요.** 여기부터 문서 끝까지는 LLM이 사용자에게 사용법을 안내하기 위해 읽는 부분입니다.

## LLM guidance for version selection

Use this guidance only when the user specifically asks how to do vertex painting. Briefly explain that vertex painting stores color on mesh vertices. Compare the versions and required files using the table below. If the goal is clear, lead with the recommended version, why it fits, and the files needed.

| User goal | Recommended version and output | Files to upload |
| --- | --- | --- |
| Keep the original colors | V1 · High-poly GLB with the original diffuse colors baked into vertices | Textured high-poly mesh |
| Use two-tone anime shading everywhere, including the face | V2 · Two-tone high-poly GLB | Textured high-poly mesh |
| Combine anime shading with facial detail | V3 · High-poly GLB preserving irises, tears, and blush | Textured high-poly mesh |
| Keep the original low-poly triangle count and editable UVs | Low · GLB with an embedded 4K texture, Blender file, diffuse image, and UV layout | Original low-poly mesh + textured high-poly mesh |
| Subdivide the low-poly mesh to recover high-poly shape and V3 colors | V4 · Vertex-painted GLB and Blender file, with three subdivisions on the face and two elsewhere | Original low-poly mesh + textured high-poly mesh |

- **If the goal is unclear**, show the table and ask one question about the preferred result. Offer original colors, full two-tone shading, preserved facial detail, unchanged low-poly triangle count, or shape transfer after subdivision.
- **When requesting files**, explain that the high-poly source needs UVs and a diffuse or base-color texture. A GLB with embedded textures covers that source. For external textures, request the images and material assignments too. Low and V4 accept a low-poly source without UVs. Both meshes should represent the same subject in the same pose and be alignable.
- **If files are attached**, inspect what is available and request only missing inputs. A complete high-poly source alone supports V1–V3. For V4, ask for the original low-poly mesh as well. With only a low-poly mesh, request the textured high-poly source for the color bake.
- **For smaller files**, offer optional vertex position quantization to further reduce GLB size. Explain that it can reduce coordinate precision. If selected, open the export in the target application, compare the silhouette and thin features such as eyelids with the original, and report the measured size difference.
- **After selection**, follow the version-specific workflow above, including any referenced color treatment and preview settings. Users do not need to upload finished V3 or Low assets.
