# Configuration default values:

## Default values:

```yaml
media_uploads_path: "%kernel.project_dir%/public/uploads/media/"
namer: "default"
quality: 80
public_path: "/uploads/media/"
remove_orphans: true
keep_original: false
use_js: false
```

## Options:

### `media_uploads_path:`

Type: **string**

The absolute path where the images will be stored.

### `namer:`

Type: **string**

Possibles values: `'default' , 'mixed', 'uuid'`

How the image name will be stored in the database. The file name will be clean to be stored.

Examples:

| original file name | **default**       | **mixed**                                 | **uuid**                                      |
| ------------------ | ----------------- | ----------------------------------------- | --------------------------------------------- |
| `'RedCar.png'`     | `'redCar.webp'`   | `'redCar-61387ca1ddbb15-68157544.webp'`   | `'1ec0f1d9-d211-6422-9082-9bb075af7050.webp'` |
| `'@car-2020!.png'` | `'car-2020.webp'` | `'car-2020-613cc9fca3b1e6-25321735.webp'` | `'1ec13145-68a5-63fc-b76c-d3097d5c2056.webp'` |

### `quality:`

Type: **int**

min: **0**, max: **100**

Compression factor for the image. Smaller value: smaller file size but lower quality, higher value: higher file size but better quality.

#### `public_path:`

Type: **string**

The path relative to the public directory of the website where the images will be stored.

### `remove_orphans:`

Type: **bool**

On update will detele the previous stored image.

### `keep_original:`

Type: **bool**

If you want to store the original uploaded file.

### `use_js:`

Type: **bool**

The bundle will automacally set it to true if the gd extension is not enabled. But yyou can choose to force the JS script to convert images. (The browser must support canvas webp conversion).

## changing values:

Create a yaml file named **image_converter.yaml** in the config/packages directory

```yaml
# config/packages/image_converter.yaml

image_converter:
  media_uploads_path: "%kernel.project_dir%/public/uploads/media/"
  namer: "default"
  quality: 80
  public_path: "/uploads/media/"
  remove_orphans: true
  keep_original: false
  use_js: false
```

Or use `onadrog:dump:config` command

See the [command wiki](https://github.com/onadrog/ImageConverterBundle/wiki/commands) for more informations.
