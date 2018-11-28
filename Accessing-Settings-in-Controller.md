Settings can be accessed in a controller using the `load` method of the service:

```
configService.load(workspaceId).then(function (configs) {
  // Find any applicable config.
  $scope.settings = configs.filter(function (cfg) {
    return cfg.targetFormId === formId;
  })[0];
}).catch(function (err) {
  znMessage(err, 'error');
});
```

A full example is maintained [here](https://github.com/Wizehive/generator-zn-plugin/blob/master/frontend/templates/src/main.controller.js).