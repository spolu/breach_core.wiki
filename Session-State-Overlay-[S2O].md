Breach is based on a Session State Overlay (S2O) to let users store and retrieve their Session State (Tabs, Cookies, Modules Data, eventually Local Storage, Modules data, ...) from any device running Breach. The end goal is to let any user log into and leverage any device running Breach.

The Session State Overlay exposes a path based API to store and fetch data associated with a path, as well as lock and communicate in realtime:
```
state = breach.state({
  user: auth
});

state.store('/path/foo/bar', data, function(err) {});
state.get('/path/foo/bar', function(err, data) {});

state.emit('/path/foo/bar', type, event);
state.on('/path/foo/bar', type, function(evt) {});

state.lock('/path/foo/bar', function(err, status) {});
state.unlock('/path/foo/bar', function(err, status) {});
```

```
state = breach.state_node({
  transient: false
});
```

Using a P2P DHT seems like a good idea as it's privacy preserving and utterly cool. Unfortunately it's mostly unpracticle for the requirements we have. To compensate for the privacy issue related with storing the user browsing data, the S2O architecture is composed of three components:
- `storage_node`: Provides the API specified for a given mount point (path)
- `session_service`: A centralized service that associate a user with its mount table. 
- `device_discovery`: A centralized service to discover devices running Breach.

