**Config** is a helper module for implementing settings forms for Zengine frontend plugins.

### Highlights

- Powerful form builder
- Multi-page forms
- Multiple configurations
- Toggling configurations on and off
- Automatic webhook management
- Highly extensible via _events_ and _custom field types_

### Installation

```shell
# Run this from your frontend plugin's src diretory.
npm i @zenginehq/frontend-config --save
```

It's crucial that this gets run inside the `plugins/myplugin/src` directory alongside your plugin's other code, if not Maya won't build it properly.

### Updating

```shell
npm i @zenginehq/frontend-config@latest --save
```

### Pictures > Words

![Config grid view](https://github.com/ZengineHQ/zn-frontend-config/blob/master/screenshots/view-grid.png)

![Tabbed forms](https://github.com/ZengineHQ/zn-frontend-config/blob/master/screenshots/form-tabs.png)

***

Continue reading about Config [[Concepts]]