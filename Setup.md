Working with Config is easy: you just drop the directive in a template, inject the service in the controller and configure it. :rocket:

```html
<!-- template.html -->
<script type="text/ng-template" id="wgn-settings">
  <wgn-config options="config"></wgn-config>
</script>

```

```js
// controller.js
plugin.controller('wgnSettingsCtrl', ['$scope', 'wgnConfigSettings', 'wgnWebhook', function ($scope, Config, webhook){
  // Create and configure a new Config instance and assign it to the $scope for the directive.
  $scope.config = new Config('My Awesome Settings')
    .multi(false)
    .copyConfig(false)
    .toggle(true)
    .help('this is some help text')
    .icon('emo-sunglasses')
    .page('First Page')
    .field({
      id: 'formId',
      name: 'Eligibility Form',
      help: 'The form which contains the eligibility data.',
      type: 'form',
      notCopyable: true,
    })
    .field({
      id: 'submittedFolder',
      name: 'Submitted Folder',
      help: 'The folder records go to when they are submitted.',
      notCopyable: false,
      type: 'folder',
    })
    .field({
      id: 'scoreField',
      name: 'Score',
      type: 'field',
      notCopyable: true,
      restrict: 'text-input|number'
    });
	
  // For advanced usage you can also listen for Config events.
  $scope.config.on('init', function (data) {
    console.log('module initialized with this data', data);
  });

  // For even more advanced usage you can enable webhook management.
  $scope.config.webhook(webhook, {
    // url: 'https://postbin/foo123'
    url: 'my-service',
    'form.id': 'formId'
  });
}]);
```

***

Continue and learn about the [[API]] or read more about [[Events]] or [[Webhooks]]