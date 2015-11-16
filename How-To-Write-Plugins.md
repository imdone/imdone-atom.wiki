imdone-atom Plugins
----
I've recently completed the first release of a plugin architecture for [imdone-atom](https://atom.io/packages/imdone-atom).  The first plugin I wrote is the [imdone-atom-github](https://atom.io/packages/imdone-atom-github) plugin, which lets you search github issues and link them to your TODO comments or create issues from TODO comments.
What follows is a guide to building your own plugins for [imdone-atom](https://atom.io/packages/imdone-atom).

Plugins are atom packages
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