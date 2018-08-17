When paired with the [@zenginehq/frontend-webhooks](https://www.npmjs.com/package/@zenginehq/frontend-webhooks) module, managing webhooks is a breeze!

Here's an example of how you might include Webhook management in the Config workflow:

```js
plugin.controller('wgnSettingsCtrl', ['$scope', 'wgnConfigSettings', 'wgnWebhook', function ($scope, Config, webhookService) {
  $scope.config = new Config('My Awesome Config')
    // Create a simply dummy form.
    .page('first page')
    .field({
      id: 'myField',
      type: 'form',
      name: 'Form'
    })
    // Enable webhook management.
    .webhook(webhookService, {
     // url: 'http://www.url.com/whatever'
      url: 'my_backend_service',
      'form.id': 'myField'      // <!----- notice this is the same as the "id" in the field defined above
    })
}]);
```

Note: The `webhookService` variable passed as the first argument to the `.webhook()` function is `wgnWebhook` from _@zenginehq/frontend-webhooks_.

## Behind the Scenes

So what's really going on here?  When we call `.webhook()` the config module will now use `wgnWebhook` to manage 3 different aspects of a webhook's lifecycle:

- **creation**: when a configuration is saved a webhook will be created for the given form, automatically passing the config id as a query string param called `config` if multiple configs are enabled

- **toggling**: if configuration toggling is enabled, whenever a configuration is enabled or disabled, the webhook will be enabled/disabled accordingly in order to remain in sync with the plugin

- **deletion**: finally, when using multiple configurations once you delete a config it's webhook is also taken to live on a farm far away and play with other webhooks

### Why are we passing the webhook service as a param to the config module?

It's a bit awkward but doing it like this means we don't need to make the config module depend on the webhook module; it merely knows to use it if its available.

## But wait, I want more control!

Hey, alright, relax!  This was supposed to be a good thing... ok, so if you want full control over how your webhooks are managed, you can still do it the old-school way using events (which is pretty much what the config module is doing for you anyway):

```js
.on('save', function (data) {
  if (!('webhookId' in data)) {
    var options = {
      url: 'check',
      'form.id': data.eligibilityForm
    };

    return Webhook.create(options).then(function (webhook) {
      data.webhookId = webhook.id;
      data.webhookKey = webhook.secretKey;
      // save updated config ...
    });
})
.on('enable', function (data) {
  return Webhook.enable(data.webhookId);
})
.on('disable', function (data) {
  return Webhook.disable(data.webhookId);
})
.on('delete', function (data) {
  return Webhook.delete(data.webhookId);
})
```