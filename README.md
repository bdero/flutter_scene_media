# flutter_scene_media

Image assets used by the [`flutter_scene`](https://github.com/bdero/flutter_scene)
README: the project logo and the demo animations.

They live in their own repository so the large source files don't
inflate `flutter_scene`'s git history or clone size. The `flutter_scene`
README references them via
`https://raw.githubusercontent.com/bdero/flutter_scene_media/main/<file>`.

## In use

The README's clips are looping AVIFs in `readme/`, each with a WebP still of the same name for browsers without AVIF. They are cut from the Flutter Scene 0.25 film, 30 fps, with no visible seam where they loop.

| Clip | Shows |
| --- | --- |
| `readme/hero.avif` | Four scenes from the film |
| `readme/frame.avif` | One shot as geometry, normals, sunlight and the final frame |
| `readme/window.avif` | Stained glass casting colored light |
| `readme/flower.avif` | Light through a petal |
| `readme/lamp.avif` | Global illumination from a lamp |
| `readme/paint.avif` | Car paint, brushed metal and carbon fiber |
| `readme/canvas.avif` | The 2D canvas in a 3D scene |
| `readme/editor.avif` | The Flutter Scene Editor |

Keep every clip under 10 MB, the most pub.dev's image proxy will fetch. `DashColorTransparent.svg` is the logo.

## Older files

Published versions of the package still point at the files in the root, so leave them in place. The `.gif` files are full-resolution sources. `raw.githubusercontent.com` serves large GIFs as `application/octet-stream`, which browsers and pub.dev will not show as images.
