A `secure` input is just like a simple password field, except that typed characters are hidden when displayed and can not be read. Only the backend services can read the values as defined in the firebase settings. It is only working currently with `configs.multiple(true)` and to enable you need to add `config.secure(true)`to your [settings.controller](https://github.com/ZengineHQ/zn-frontend-config/wiki/API.

It requires that your firebase rules have the `secureSettings` entry as described below:
```
{
	"rules": {
		"$workspaceId": {
			"settings": {
				".read": "auth.workspaces[$workspaceId] != null",
				".write": "auth.workspaces[$workspaceId] != null && (auth.workspaces[$workspaceId] === 'admin' || auth.workspaces[$workspaceId] === 'owner' || auth.workspaces[$workspaceId] === 'server')"
			},
			"secureSettings": {
				".read": "auth.workspaces[$workspaceId] != null && auth.workspaces[$workspaceId] === 'server'",
				".write": "auth.workspaces[$workspaceId] != null && auth.workspaces[$workspaceId] === 'server'"

			}
		}
	}
}
```

It has the following extra setting:
- **placeholder**: Optional. Some content to display when the input is blank.

```js
config.field({
  id: 'mySecure',
  name: 'Write Anything',
  type: 'secure',
});
```

***

Previous: [[Textarea Input]] 

Next: [[Number Input]]