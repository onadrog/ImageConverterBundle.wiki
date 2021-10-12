# Console commands:

```bash
onadrog:debug:config
onadrog:dump:config
onadrog:make:entity [options] <args>
```

### `onadrog:debug:config`:

Will display the configuration for the bundle.

### `onadrog:dump:config`:

Will create a yaml configuration file.


### `onadrog:check:reqs`:
Check if all the requirements are met.

PHP must be equal or gretter to 8.

Gd is not neccessary see [configuration](https://github.com/onadrog/ImageConverterBundle/wiki/configuration) for more details.
### `onadrog:make:entity`:

Will autogenerate a Doctrine class and repository. (e.g. [default template](https://github.com/onadrog/ImageConverterBundle/wiki/usage#simple_entity))

#### `option`:

`-i, --interactive`: Change interactively the default properties for the given entity.

If no values are given the defaults one are used.

(defaults are: 'fileName', 'fileSlug', 'fileAlt','fileDimension')

#### `Argument`:

`name`: The name of the entity.

## Note:

Without args the command will ask for the entity class name.

Without options it will create entity with default bundle properties.

If the Entity class already exist it will add the needed properties, but for the time being attributes still have to be added [**manually**](https://github.com/onadrog/ImageConverterBundle/wiki/usage). (waiting for the [PR#920](https://github.com/symfony/maker-bundle/pull/920) to be merged).
