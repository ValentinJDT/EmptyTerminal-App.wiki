# Create your terminal the way you want it !

You can make your own feature in kotlin language :
1. Plugins
2. Commands

By default, in app, you can :
- Load / unload addons
- Use custom event system (looks like Spigot event system, `EventRegister.getInstance()`)
- Create custom addons directory (`PluginLoader.createInstance<T>()` or `PluginLoader.getInstance<T>()`)
- Get / change command error message (`App.commandUnknownMessage`)
- Get / change global working directory (`App.workingDir`)

> _App::class_ and _PluginLoader::class_ are not included in API dependency. You need to import EmptyTerminal jar like API jar.<br/>
> _EventRegiter::class_ is included in EmptyTerminal jar but you can import it from [EventAPI](https://github.com/ValentinJDT/EventAPI) jar.

## [Start the terminal](https://github.com/ValentinJDT/EmptyTerminal-App/wiki/Start-the-terminal)

* [Installation](https://github.com/ValentinJDT/EmptyTerminal-App/wiki/Start-the-terminal#installation)
* [Build it](https://github.com/ValentinJDT/EmptyTerminal-App/wiki/Start-the-terminal#build)
* [Deploy it](https://github.com/ValentinJDT/EmptyTerminal-App/wiki/Start-the-terminal#deploy-it)

## [Addons](https://github.com/ValentinJDT/EmptyTerminal-App/wiki/Addons)

* [Install addons](https://github.com/ValentinJDT/EmptyTerminal-App/wiki/Addons#install-addons)
* [Create a plugin](https://github.com/ValentinJDT/EmptyTerminal-App/wiki/Addons#create-a-plugin)
* [Create a command](https://github.com/ValentinJDT/EmptyTerminal-App/wiki/Addons#create-a-command)
* [Build an addon](https://github.com/ValentinJDT/EmptyTerminal-App/wiki/Addons#build-an-addon)