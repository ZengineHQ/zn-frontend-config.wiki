The Config API exposes a handful on methods for building your configuration page.

- **title(_string_)**: Customize the heading that will be displayed at the top of the page
- **icon(_string_)**: Customize the icon to display next to heading
- **help(_string_)**: Customize the help text that will be displayed below the heading
- **multi(_boolean_)**: One of `true` to support multiple configurations or `false` to have a single configuration. Defaults to `false`
- **copyConfig(_boolean_)**: One of `true` to support copy of configuration in multi configurations or `false` disable copy. Defaults to `false`
- **toggle(_boolean_)**: One of `true` to allow enabling and disabling a configuration (ie: to prevent webhooks running) or `false` for configurations to be always on. Defaults to `true`
- **display(_string_)**: One of `'list'` or `'grid'` will set the initial display type. Defaults to `'grid'`. (as of 3.10.1)
- **page(_string_)**: Add a page, simply give it a unique title
- **field(_object_)**: Add a field
- **secure(_boolean_)**: Allows the usage of secure fields which requires [secureSettings](https://github.com/ZengineHQ/zn-frontend-config/wiki/Secure-Input) setup

There are also a couple methods for more advanced use cases:

- **id(_string_)**: Create an identifier for each instance
- **fieldType(_object_)**: Defines a custom field type
- **on(_string_, _function_)**: Registers a callback to run when a given event occurs

***

Continue to read more about [[Pages]] and [[Fields]], skip and learn about [[Events]] or maybe go all out and learn about [[Custom Field Types]]
