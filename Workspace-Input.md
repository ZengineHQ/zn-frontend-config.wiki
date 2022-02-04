A `workspace` input is a dropdown that allows you to pick one of the workspaces you have access to.

It has the following extra settings:

- **exclusive**: One of `true` to make it so that once picked for one input a workspace may not be picked for any others or `false` to let the same form be selected more than once. Defaults to `true`.

```js
config.field({
  id: 'myWorkspace',
  name: 'Pick a workspace',
  help: 'This is some help text',
  exclusive: false,
  type: 'workspace'
});
```

- **filter**: Optional. A function used to filter the workspaces in the dropdown.

```js
const workspaceIds = [1, 2, 3];

config.field({
  id: 'myWorkspace',
  name: 'Pick a workspace',
  help: 'This is some help text',
  type: 'workspace',
  filter: function(ws) {
	  return workspaceIds.includes(ws.id);
  }
});
```

- **orderBy**: Optional. The key used to sort the workspace list. The default is `id`. To sort in reverse order, prefix with a `-` character.

```js
config.field({
  id: 'myWorkspace',
  name: 'Pick a workspace',
  help: 'This is some help text',
  type: 'workspace',
  orderBy: 'name'
});
```

***

Previous: [[Choice Input]] 

Feeling fancy? [[Events]]