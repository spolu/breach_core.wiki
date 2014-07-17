Welcome to the API reference wiki. This document will explain what methods are available when building your own modules.

## Tabs [source](https://github.com/breach/breach_core/blob/master/lib/core_tabs.js)
The Tabs module is in charge of tracking and managing tab states.

### Methods
- [Close](#close)
- [Show](#show)
- [Focus](#focus)
- [Get](#get)
- [Load URL](#load-url)
- [Back or Forward](#back-or-forward)
- [Reload](#reload)
- [Find Next](#find-next)
- [Find Stop](#find-stop)
- [Devtools](#devtools)
- [Set Context Menu Builder](#set-context-menu-builder)
- [New Tab URL](#new-tab-url)
- [State](#state)

#### Close
Closes a tab by ID, can specify another name to make visible.

```javascript
breach.module('core').call('tabs_close', { id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc' }, function() {
  if (err) console.log('err: %s', err);
});
```

#### Show
Makes a specified tab visible.

```javascript
breach.module('core').call('tabs_show', { id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc' }, function(err) {
  if (err) console.log('error: %s', err);
});
```

#### Focus
Focuses the tabs (and make it visible before if needed).

```javascript
breach.module('core').call('tabs_focus', { id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc' }, function(err) {
  if (err) console.log('error: %s', err);
});
```

#### Get
Retrieves the opened tabs.

```javascript
breach.module('core').call('tabs_get', { id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc' }, function(err) {
  if (err) console.log('error: %s', err);
});
```

#### Load URL
Loads the specified url in the specified tab.

```javascript
breach.module('core').call('tabs_load_url', { id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc' }, function(err) {
  if (err) console.log('error: %s', err);
});
```

#### Back or Forward
Go back for the specified tab.

```javascript
breach.module('core').call('tabs_back_or_forward', { id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc' }, function(err) {
  if (err) console.log('error: %s', err);
});
```

#### Reload
Reload the specified tab.

```javascript
breach.module('core').call('tabs_reload', { id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc' }, function(err) {
  if (err) console.log('error: %s', err);
});
```

#### Find Next

#### Find Stop

#### Dev Tools
Retrieve the devtools URL for the given tab.

```javascript
breach.module('core').call('tabs_devtools', { id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc' }, function(err) {
  if (err) console.log('error: %s', err);
});
```

#### Set Context Menu Builder
```javascript
breach.module('core').call('tabs_set_context_menu_builder', { id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc' }, function(err) {
  if (err) console.log('error: %s', err);
});
```

#### New Tab URL
Sets the new tab URL as well (also used as default URL).

```javascript
breach.module('core').call('tabs_new_tab_url', { id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc' }, function(err) {
  if (err) console.log('error: %s', err);
});
```

#### State
Retrieves the current tabs state (normally sent through push_state).

```javascript
breach.module('core').call('tabs_state', { id: '881d3dc8c12b8c8a08db935a292d448ceed6c3fc' }, function(err) {
  if (err) console.log('error: %s', err);
});
```