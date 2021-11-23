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

You can also include multiple webhooks,

```js
plugin.controller('wgnSettingsCtrl', ['$scope', 'wgnConfigSettings', 'wgnWebhook', function ($scope, Config, webhookService) {
  $scope.config = new Config('My Awesome Config')
    .page('first page')
    .field({
      id: 'formOne',
      type: 'form',
      name: 'Form One'
    })
    .field({
      id: 'formTwo',
      type: 'form',
      name: 'Form Two'
    })
    // Enable webhook management with an array of configuration objects.
    .webhook(webhookService, [
        {
            url: 'first-service',
            'form.id': 'formOne' // same as the form id above
        },
        {
            url: 'second-service',
            'form.id': 'formTwo' // same as the form id above
        }
    ]);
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

## Activity Filter

The activity filter is a way of only receiving webhooks when a certain activity happens. For an automation, it's likely that the automation doesn't need to receive delete events. In this case, the activity filter can be used to specify that the webhook should only fire for create and update actions.

```js
.webhook(webhookService, {
  url: 'my_backend_service',
  'form.id': 'myField',
  activityFilter: {
    actions: ['create', 'update']
  }
})
```

One common use case is to use a folder change as a trigger for an automation. To only receive webhooks when a record moves into a certain folder, you can specify a folder id in the activity filter:

```js
.webhook(webhookService, {
  url: 'my_backend_service',
  'form.id': 'myField',
  activityFilter: {
    actions: ['create', 'update'],
    folder: {
      id: 1000
    }
  }
})
```

In the above case, the folder id was hard coded, but usually you will be prompting the user to specify a folder using a folder field picker. To support a user supplied folder id, use `replaceFolder` with the folder field as the folder id value, like below:

```js
.webhook(webhookService, {
  url: 'my_backend_service',
  'form.id': 'myField',
  activityFilter: {
    actions: ['create', 'update'],
    folder: {
      id: {
        replaceFolder: 'folderIdField'
      }
    }
  }
})
```

The activity filter should be used whenever possible to limit the number of outgoing webhooks to your service. This is the preferred way of evaluating whether an action should be taken by a webhook, rather than doing similar evaluation in your webhook logic.

## Record Filter

Webhooks can be fine-tuned using the filter parameter to respond only to events that pertain to certain records. Refer to the [filter documentation](https://zenginehq.github.io/developers/rest-api/conventions/data-filters/) for more details on possible filter configurations.

**Important**: note that webhooks will always fire when a record matching this filter is created, updated, or deleted. Specifying a filter does not fire just once when the webhook first matches the filter conditions. If you only want a webhook to fire when a record moves into a folder, see the Activity Filter above.

To create a webhook with a filter using the Config module, simply include your filter in the webhook options:

```js
.webhook(webhookService, {
  url: 'my_backend_service',
  'form.id': 'myField',
  filter: {
    and: [
      {
        prefix: '',
        attribute: 'field123', // more on this below
        value: 'a specific value'
      }
    ]
  }
})
```

Of course, the filter syntax in this example is exactly what the Zengine API is expecting to receive, and it is important to note that webhook creation will fail if this syntax is not exact (and any field IDs must reference actual fields attached to the actual record being watched). However, in the likely event that we do not know or can't predict exact field IDs or desired filter values in advance, we can abstract the attribute/value properties from the Config fields that most likely hold those values, using this syntax:

```js
.field({
  id: 'user-selected-mode',
  type: 'custom-dropdown', // Build custom dropdown to handle prefix options
  name: 'Mode for filtering webhooks'
})
.field({
  id: 'user-selected-field',
  type: 'field',
  name: 'Trigger Webhook Field'
})
.field({
  id: 'user-selected-value',
  type: 'number',
  name: 'Threshold for triggering webhook'
})
.webhook(webhookService, {
  url: 'my_backend_service',
  'form.id': 'myField',
  filter: {
    and: [
      {
        prefix: { replaceValue: 'user-selected-mode' },
        attribute: { replaceField: 'user-selected-field' },
        value: { replaceValue: 'user-selected-value' }
      }
    ]
  }
})
```

**Important**: if you are building a custom dropdown for prefixes, for the 'equals' relationship, use `'is'` instead of `''`, as an empty string does not pass form validation. The frontend-config will automatically adjust `'is'` to `''` when saving your filter. If you are hard-coding the prefix, use `''` like usual, as this will not need to pass any form validation.

In this example, the filter has been set up so that the webhook only triggers when the value of a user-determined field matches up in a user-determined way (i.e. greater than, less than, equal to, etc.) to a user-determined numeric threshold. If the user selects a field with ID of 456, a mode of 'min', and a threshold value of 5, then the resulting filter used to create this webhook will be:

```js
{
  and: [
    {
      prefix: 'min',
      attribute: 'field456',
      value: 5
    }
  ]
}
```

Use `replaceField` when the value will be a field ID that needs to be prefixed with 'field', and `replaceValue` for all other values that don't require augmentation. Naturally, because a prefix cannot be a field ID, using `replaceField` with prefix will break your plugin, as will allowing users to select a prefix that is not accepted by the Zengine API.

## Multiple Webhooks
Need multiple webhooks in your plugin? Just pass an array to the `.webhook` function as follows:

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
    .field({
      id: 'myOtherField',
      type: 'form',
      name: 'Form'
    })
    .webhook(webhookService, [{
      url: 'my_backend_service',
      'form.id': 'myField'
    }, {
      url: 'my_other_backend_service',
      'form.id': 'myOtherField'
    }])
}]);
```

which will save your webhook ids/keys as `webhook0Id`, `webhook1Id` `webhook0Key`, `webhook1Key` in firebase.

## But wait, I want more control!

Hey, alright, relax!  This was supposed to be a good thing... ok, so if you want full control over how your webhooks are managed, you can still do it the old-school way using events (which is pretty much what the config module is doing for you anyway):

```js
.on('beforeSave', function (data) {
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
  }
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
