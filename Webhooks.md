Here's an example of how you might include Webhook management in the Config workflow:

```js
$scope.config = new Config('My Awesome Config')
  // Create a simply dummy form.
  .page('first page')
  .field({
    id: 'myField',
    type: 'form',
    name: 'Form'
  })
  // Now for the part we care about, subscribe to these events.
  .on('save', mySaveHook)
  .on('enable', myEnableHook)
  .on('disable', myDisableHook)
  .on('delete', myDeleteHook);
```

See where this is going?

Now we can implement each callback function:

```js
// The "save" event gets fired right before the configuration is saved, 
// we can use this to create a webhook and return its id and secret key 
// so that they get stored with the rest of the config in Firebase.

function mySaveHook(config) {
  if (!('webhookId' in config)) {
    return myWebhookService.create(config).then(function (webhookData) {
      config.webhookId = webhookData.id;
      config.webhookKey = webhookData.secretKey;
      return config;
    });
  }
}

// The enabled and disabled events get fired right before updated config gets
// saved after being enabled/disabled so if something goes wrong we can undo the
// change before it gets saved.

function myEnableHook(config) {
  if ('webhookId' in config && config.webhookId) {
    return myWebhookService.enable(webhookId).then(function () {
      // We always want to make sure we're returning the same object we got or nothing
      // at all because whatever gets returned will be added the config.
      return config;
    }).catch(function (err) {
       znMessage('Oops, something went wrong', 'error');
       config.enabled = false;
       return config;
    });
  }
}

// You get the picture for disabling and updating...
```

### Companion module

When working with Webhooks in a Zengine frontend plugin you might want to consider using the [@zenginehq/frontend-webhooks](https://www.npmjs.com/package/@zenginehq/frontend-webhooks) package to help out and save time.