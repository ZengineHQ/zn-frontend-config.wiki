Working with Multi Config is easy: you just drop in the directive in a template, inject the service in the controller and configure it.

```html
<!-- template.html -->
<script type="text/ng-template" id="wgn-settings">
	<wgn-multi-config options="config"></wgn-multi-config>
</script>

```

```js
// controller.js
plugin.controller('wgnSettingsCtrl', ['$scope', 'wgnMultiConfigSettings', function ($scope, multiConfigSettings) {
  // Instantiate a new object instance and use the fluid api to set up your settings page.
  // It has sensible defaults built in so everything is optional.
  $scope.config = new multiConfigSettings('My Awesome Settings')
    .multi(false)
    .toggle(true)
    .help('this is some help text')
    .icon('emo-devil')
    .page('First Page')
    .field({
      id: 'formId',
      name: 'Eligibility Form',
      help: 'The form which contains the eligibility data.',
      type: 'form'
    })
    .field({
      id: 'submittedFolder',
      name: 'Submitted Folder',
      help: 'The folder records go to when they are submitted.',
      type: 'folder',
    })
    .field({
      id: 'eligibleFolder',
      name: 'Eligible Folder',
      help: 'The folder records go to when they are eligible.',
      type: 'folder',
    })
    .page('Second Page')
    .field({
      id: 'ineligibleFolder',
      name: 'Ineligible Folder',
      help: 'The folder records go to when they are ineligible.',
      type: 'folder',
      belongsTo: 'formId'
    });
	
  // For advanced usage you can also listen for certain multi config events.
  $scope.config.on('init', function (data) {
    console.log('module initialized with this data', data);
  });

  $scope.config.on('preSave', function (data) {
    // You can alter the data being saved.
    data.foo = 'bar';
    return data;
  });
}]);
```