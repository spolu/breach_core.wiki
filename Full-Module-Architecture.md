This page serves as an early design documentation for Breach fully modularized architecture.

### Module Storage, Versioning and Discovery

The module architecture is based on GitHub, a module being a public GitHub repository. Modules are referenced by github URLs path `{user|organization}/{repository}`. This lets users activate a module simply by providing its GitHub path. Version information can be attached to a module through the use of git tags with the syntax `vXX.YY.ZZ`.

Unless specified by version, a module will be automatically updated by breach. The user shall be prompted of such updates before they take place. Breach tracks version of a module thanks to the tag information available on the module Github repository.

Module Discovery is not in the scope of this specification. It could be entirely outsourced to third parties or provided by breach.cc and accessible from Breach itself. (See npm, vim scripts, etc... for inspiration).

### Module Architecture

Modules run in a separate process. This offers isolation with the main Breach process and permits the enforcement of ACLs on what a module can or cannot do with the browser. By overriding the `require` function in the child process we will also be able to enforce ACL on the node.JS native APIs.

This is up for discussion, but there's a good chance that we want Breach to maintain a state of the current  opened pages and windows as this is a piece of information that needs to be centrally synchronized and accessed and altered by many different modules (think `stack` and `box`) This state is simply the unordered state of pages opened and the currently opened page.

Therefore the role of breach is to repackage and expose the ExoBrowser API into a controlled API provided to node modules running in a separate process.

### Module API

Insights on the adequate API will probably be acquired by modularizing the existing `stack` and `box` controls in the current version of Breach (`v0.1.2`).

Obviously, modules will have access to parts of the ExoBrowser API. Additionally we need to assess the usefulness of additional APIs: module initialization and module communication, navigation state, security.

#### Module Initialization API

In particular initialization order as they will be competing for the same resources.

#### Module Communication API

Breach will provide an infrastructure for modules to publicize themselves and communicate between one another. This will help module developpers create modules that can collaborate.

#### Navigation State

Navigation state, open browser windows and pages should be exposed by breach to the modules. Modification to this state should be done through an API exposed by breach to all modules, along with the appropriate notification mechanisms (see current version of `stack`)

#### Security

This may be out of scope for now but we might want to provide ACLs on the ExoBrowser API. This could be as simple as having modules declare what they require in their package.json and enforce that they do not use anything else that what they declare

```
var breach = require('breach');

var module = breach.module({
  name: 'test'
});

module.on('cleanup', function(cb_) {});
module.on('init', function(breach, cb_) {});
module.on('shutdown, function(cb_) {});

breach.browsers();
breach.pages(bid);
breach.page(bid, pid);
```

### Roadmap

- Propose basic initialisation and communication API for modules
- Modularize stack and box
