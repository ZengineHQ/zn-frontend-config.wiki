In order to leverage multiple configs in your backend services it's recommended to always pass the following query string parameter to both `znPluginData` requests and also webhook urls: `'?config=' + encodeURI(config.$id)` 

Then in your backend service:

```js
const configId = eventData.request.query.config;

if (!configId){
  return eventData.response.status(403).send('Config id required');
}

// Vanilla (boo)
firebase().child(workspaceId).child('settings').child(configId).once('value', snapshot => {
  settings = snapshot.val();
  console.log('settings', settings);
});

// Using the backend firebase helper (awesome)
const $firebase = require('@zenginehq/backend-firebase');
$firebase.load([workspaceId, 'settings', configId]).then(settings => {
  console.log('settings', settings);
});
```

***

Previous: [Index](https://github.com/ZengineHQ/zn-frontend-multi-config/wiki/Cookbook)

Next: [[Webhooks]]