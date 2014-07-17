Welcome to the breach API reference wiki. This document details the methods that are available when building your own modules.

*For more information on creating a module please refer to the wiki on [creating a new module](https://github.com/breach/breach_core/wiki/Creating-a-new-module).*

## Tabs [source](https://github.com/breach/breach_core/blob/master/lib/core_tabs.js)
The Tabs module is in charge of tracking and managing tab states.

### Methods
- [Close](#tabs-close)
- [Show](#tabs-show)
- [Focus](#tabs-focus)
- [Get](#tabs-get)
- [Load URL](#tabs-load-url)
- [Back or Forward](#tabs-back-or-forward)
- [Reload](#tabs-reload)
- [Find Next](#tabs-find-next)
- [Find Stop](#tabs-find-stop)
- [Devtools](#tabs-devtools)
- [Set Context Menu Builder](#tabs-set-context-menu-builder)
- [New Tab URL](#tabs-new-tab-url)
- [State](#tabs-state)

#### Tabs Close
Closes a tab by ID, can specify another name to make visible.
Install the specified module.

Name  | Required | Description                   | Example
----- | -------- | ----------------------------- | -----------------------
id    | required | The tab ID.                   | 881d3dc8c12b8c8a08db935a292d448ceed6c3fc
focus | optional | Whether to focus on the page. | true

```javascript
breach.module('core').call('tabs_close', {
  id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc'
}, function(err, res) {
  // ...
});
```

#### Tabs Show
Makes a specified tab visible.

Name  | Required | Description                   | Example
----- | -------- | ----------------------------- | -----------------------
id    | required | The tab ID.                   | 881d3dc8c12b8c8a08db935a292d448ceed6c3fc
focus | optional | Whether to focus on the page. | true

```javascript
breach.module('core').call('tabs_show', {
  id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc'
}, function(err, res) {
  // ...
});
```

#### Tabs Focus
Focuses the tabs (and make it visible before if needed).

Name  | Required | Description | Example
----- | -------- | ----------- | -----------------------
id    | required | The tab ID. | 881d3dc8c12b8c8a08db935a292d448ceed6c3fc

```javascript
breach.module('core').call('tabs_focus', {
  id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc'
}, function(err, res) {
  // ...
});
```

#### Tabs Get
Retrieves the opened tabs.

Name  | Required | Description | Example
----- | -------- | ----------- | -----------------------
id    | optional | The tab ID. | 881d3dc8c12b8c8a08db935a292d448ceed6c3fc

```javascript
breach.module('core').call('tabs_get', {
  id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc'
}, function(err, res) {
  // ...
});
```

#### Tabs Load URL
Loads the specified url in the specified tab.

Name  | Required | Description  | Example
----- | -------- | ------------ | -----------------------
id    | required | The tab ID.  | 881d3dc8c12b8c8a08db935a292d448ceed6c3fc
url   | optional | The tab URL. | true

```javascript
breach.module('core').call('tabs_load_url', {
  id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc'
}, function(err, res) {
  // ...
});
```

#### Tabs Back or Forward
Go back for the specified tab.

Name   | Required | Description                 | Example
------ | -------- | --------------------------- | -----------------------
id     | required | The tab ID.                 | 881d3dc8c12b8c8a08db935a292d448ceed6c3fc
offset | optional | The number of tabs to skip. | true

```javascript
breach.module('core').call('tabs_back_or_forward', {
  id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc'
}, function(err, res) {
  // ...
});
```

#### Tabs Reload
Reload the specified tab.

Name  | Required | Description | Example
----- | -------- | ----------- | -----------------------
id    | required | The tab ID. | 881d3dc8c12b8c8a08db935a292d448ceed6c3fc

```javascript
breach.module('core').call('tabs_reload', {
  id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc'
}, function(err, res) {
  // ...
});
```

#### Tabs Find Next

#### Tabs Find Stop

#### Tabs Dev Tools
Retrieve the devtools URL for the given tab.

```javascript
breach.module('core').call('tabs_devtools', {
  id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc'
}, function(err, res) {
  // ...
});
```

#### Tabs Set Context Menu Builder
```javascript
breach.module('core').call('tabs_set_context_menu_builder', {
  id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc'
}, function(err, res) {
  // ...
});
```

#### Tabs New Tab URL
Sets the new tab URL as well (also used as default URL).

Name  | Required | Description      | Example
----- | -------- | ---------------- | ----------------------------
url   | required | The new tab URL. | http://127.0.0.1:8888/newtab

```javascript
breach.module('core').call('tabs_new_tab_url', {
  id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc'
}, function(err, res) {
  // ...
});
```

#### Tabs State
Retrieves the current tabs state (normally sent through push_state).

```javascript
breach.module('core').call('tabs_state', {
  id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc'
}, function(err, res) {
  // ...
});
```

## Modules [source](https://github.com/breach/breach_core/blob/master/lib/core_module.js)

### Methods

- [Add](#modules-add)
- [Install](#modules-install)
- [Remove](#modules-remove)
- [Update](#modules-update)
- [Run](#modules-run)
- [Kill](#modules-kill)
- [List](#modules-list)

#### Modules Add
Add the specified module.

Name | Required | Description              | Example
---- | -------- | ------------------------ | -----------------------
path | required | The git repository path. | github:breach/mod_strip

```javascript
breach.module('core').call('modules_add', {
  path: 'github:breach/mod_strip'
}, function(err, res) {
  // ...
});
```

#### Modules Install
Install the specified module.

*Note: Before installing you must [add the module](#modules-add).*

Name | Required | Description              | Example
---- | -------- | ------------------------ | -----------------------
path | required | The git repository path. | github:breach/mod_strip

```javascript
breach.module('core').call('modules_install', {
  path: 'github:breach/mod_strip'
}, function(err, res) {
  // ...
});
```

#### Modules Remove
Remove the specified module.

Name | Required | Description              | Example
---- | -------- | ------------------------ | -----------------------
path | required | The git repository path. | github:breach/mod_strip

```javascript
breach.module('core').call('modules_remove', {
  path: 'github:breach/mod_strip'
}, function(err, res) {
  // ...
});
```

#### Modules Update
Update the specified module.

Name | Required | Description              | Example
---- | -------- | ------------------------ | -----------------------
path | required | The git repository path. | github:breach/mod_strip

```javascript
breach.module('core').call('modules_update', {
  path: 'github:breach/mod_strip'
}, function(err, res) {
  // ...
});
```
#### Modules Run
Runs the specified module by the path.

Name | Required | Description              | Example
---- | -------- | ------------------------ | -----------------------
path | required | The git repository path. | github:breach/mod_strip

```javascript
breach.module('core').call('modules_run', {
  path: 'github:breach/mod_strip'
}, function(err, res) {
  // ...
});
```

#### Modules Kill
This method will kill a module process and then return the module details to your callback.

##### Arguments

Name | Required | Description              | Example
---- | -------- | ------------------------ | -----------------------
path | required | The git repository path. | github:breach/mod_strip

```javascript
breach.module('core').call('modules_kill', {
  path: 'github:breach/mod_strip'
}, function(err, res) {
  // ...
});
```

#### Modules List
List all the installed modules.

```javascript
breach.module('core').call('modules_list', {
  
}, function(err, res) {
  // ...
});
```