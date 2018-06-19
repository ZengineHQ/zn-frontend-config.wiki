Various events are emitted at various stages of the multi config workflow and can be used to achieve deeper customization for more complex settings forms.

In order to react to an event you simply register a handler using `.on()`:

```js
config.on('init', function (data) {
  console.log('config was initialized with', data);
});
```

A few special events allow you to modify config data.  See the [[Cookbook]] for more examples.

```js
// Alter configuration data just before it's saved into Firebase.
config.on('preSave', function (data) {
  data.foo = 'bar';
  return data;
});
```

You can chain `on()` calls as much as you want to subscribe to any number of events but at the moment you can only register a single callback.

The following events exist:

- `init` when all firebase data has been loaded and the plugin has initialized, receives the data fetched from Firebase
- `add` when a new configuration is created, receives the barebones configuration object that will be used. This is useful if you need to perform some first-time setup for new configurations
- `save` before configuration is saved, receives the config as a param. This is useful if you need to perform some last minute changes or even if you need to create a webhook and add its `id` and `secret key` to the config
- `edit` when a configuration is selected for editing, receives the config as a param
- `discard` when changes are being discarded for the config being edited, receives no params. This is useful if you need to perform additional cleanup or perform any extra action such as going to a default tab
- `delete` when a configuration is deleted, receives the config as a param. This is useful to do some additional cleanup such as delete a webhook
- `enable` when a configuration is enabled, useful to enable a webhook
- `disable` when a configuration is disabled, useful to disable a webhook

***

Continue on and learn about our first input type the [[Form Input]]