imdone-atom Plugins
----
I've recently completed the first release of a plugin architecture for [imdone-atom](https://atom.io/packages/imdone-atom).  The first plugin I wrote is the [imdone-atom-github](https://atom.io/packages/imdone-atom-github) plugin.  It lets you create issues from TODO comments or search github issues and link them.

What follows is a guide to building your own plugins for [imdone-atom](https://atom.io/packages/imdone-atom).  I would recommend cloning and studying  [imdone/imdone-atom-github](https://github.com/imdone/imdone-atom-github) as you read this post.  I always like a good example!

Plugins are atom packages!
----
Plugins are just atom packages that implement some imdone-atom specific interfaces.

imdone-atom exposes it's plugin architecture through a service interface.  To consume it, add the following to your plugin's package.json.

```javascript
  "consumedServices": {
    "imdone": {
      "versions": {
        "^1.0.0": "consumeImdone"
      }
    }
  }
```

The main class
----
Lets start with the main class...
imdone-atom exposes the [plugin-manager](https://github.com/imdone/imdone-atom/blob/master/lib/plugin-manager.coffee).  This is where the plugin should be added and removed.  Don't misbehave!

```coffeescript
Plugin = require './plugin'
module.exports = ImdoneAtomGithub =
  config:
    defaultIssueMetaKey:
      description: 'The default meta key for github issues'
      type: 'string'
      default: 'issue'
    accessToken:
      description: 'Github personal access token. [Get one](https://github.com/settings/tokens/new?description=imdone-atom)'
      type: 'string'
      default: 'none'

  deactivate: ->
    @imdone.removePlugin Plugin if (@imdone && @imdone.removePlugin)

  consumeImdone: (@imdone) ->
    @imdone.addPlugin(Plugin) if (@imdone && @imdone.addPlugin)
```

The plugin class
----
### @pluginName
The @pluginName must be unique, so it's best to do this...
```coffee
module.exports =
class Plugin extends Emitter
  @pluginName: require('../package.json').name
```

### constructor
```coffee
constructor: (imdoneRepo, pluginViewInterface) ->
```
The constructor takes two params, [imdoneRepo](https://github.com/imdone/imdone-core/blob/master/lib/repository.js) and pluginViewInterface.

#### PluginViewInterface
This is a small object that extends Emitter and exposes the following methods

##### pluginViewInterface#showPlugin
```coffee
  showPlugin: (plugin) ->
```
Show plugin should be called with a plugin instance when you are ready to show your plugin.  Typically this is done when the plugin's taskButton is clicked. (We'll talk about that soon).

##### pluginViewInterface#selectTask
```coffee
  selectTask: (id) ->
```
if you want to highlight a task, call selectTask with the task id.  If you use this when a task icon is clicked and then update the repo, be sure to call this again when `board.update` is emitted.

### plugin#isReady
```coffee
  isReady: ->
```
Should return true if the plugin is ready to be shown, false if not.

### plugin#getView
```coffee
  getView: ->
```
This must return a jquery object, or space-pen-view and is displayed in the bottom pane of the imdon-atom tab when `imdoneViewInterface.showPlugin(plugin)` is called.

### plugin#taskButton
```coffee
taskButton: (id) ->
```
This must return a jquery link with an icon that will be displayed in each task.  `id` is the task id and can be used when calling selectTask.
If you want to show the plugin when this button is clicked, add a `click` event listener that calls pluginViewInterface.showPlugin

### Events
If your plugin depends on an async process to be fully initialized you should extend Emitter and return false on `isReady` until it completes then emit `ready` when it's done.

Conclusion
----
I hope this has been helpful.  Feel free to contact me with any questions or thoughts on future plugins.  I'm always happy to help.  You can reach me on twitter [@imdoneio](https://twitter.com/home?status=@imdoneio%20) or [@jessepiascik](https://twitter.com/home?status=@jessepiascik%20).
