Breach is based on a Session Store Overlay (S2O) to let users store and retrieve their Session State (Tabs, Cookies, Modules Data, Local Storage, ...) from any device running Breach. The end goal is to let any user log into and leverage any device running Breach with or without previous knownledge of the device.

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

Using a P2P DHT seems like a good idea as it's privacy preserving and utterly cool. Unfortunately it's mostly unpracticle for the requirements we have. To compensate for the privacy issue related with storing the user browsing data, the S2O architecture is composed of three components:
- `storage_node`: Provides the API specified for a given mount point (path)
- `session_service`: A centralized service that associate a user session with its mount table. 
- `discovery_service`: A centralized service to discover devices running Breach.

Storage Nodes can be hosted by the user or provided by third party services. Only the Session and Discovery Services are centralized but they do not store any critical information (the information the Session Service stores can even be encrypted).

