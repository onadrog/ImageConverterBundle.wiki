# Twig extension:

## Usage:

```twig
{% extends 'base.html.twig' %}

{% block body %}
    {{ image_converter_img(foo) }}
{% endblock %}
```

Will return an image tag as follow:

```html
<body>
  <img
    class="image_converter_img"
    alt="the alt name provided"
    src="/uploads/media/foo.webp"
    width="150"
    height="150"
    loading="lazy"
  />
</body>
```

## Passing parameters:

```twig
{% extends 'base.html.twig' %}

{% block body %}
    {{ image_converter_img(foo, false, 'my_class_name') }}
{% endblock %}
```

Will return an image tag as follow:

```html
<body>
  <img
    class="my_class_name"
    alt="the alt name provided"
    src="/uploads/media/foo.webp"
    width="150"
    height="150"
  />
</body>
```

## Parameters:

| Parameter   | Type       | Required  | Default                 |
| ----------- | ---------- | --------- | ----------------------- |
| `$val`      | **object** | **true**  | **null**                |
| `$lazyload` | **bool**   | **false** | **true**                |
| `className` | **string** | **false** | **image_converter_img** |

## function signature:

````php
image_converter_img(object $value,bool $lazyLoad = true,string $classname = 'image_converter_img'): string
    ```
````
