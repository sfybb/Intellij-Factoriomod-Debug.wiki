This Page will guide you through anything you need to know in order to debug FMTK with this plugin.

## Step 0: A project and this plugin
While this plugin does not require any source code in your project in order to execute or debug Factorio, you still need to [create](https://www.jetbrains.com/help/idea/new-project-wizard.html#new-project-no-frameworks) or [import](https://www.jetbrains.com/help/idea/import-project-or-module-wizard.html#open-project) a project.

After that you can [install](https://www.jetbrains.com/help/idea/managing-plugins.html#install_plugin_from_disk) the NodeJSArgs version of this plugin from the `.zip` File.

## Step 1: A run configuration
Now it is time to [create and configure a run configuration](Configuring-a-run-debug-configuration) for Factorio.

It should be mentioned that the FMTK directory only requires a `package.json` file where the top-level property `main` references the JavaScript file you want to execute. This file can be anywhere on your system but must be relative to the `package.json`.

Lastly you need to enter your desired arguments for NodeJs so you can debug FMTK. I recommend you set this to `--inspect-brk` so NodeJs automatically waits for you to connect your desired JavaScript debugger.

Don't forget to apply any changes you may have made!

## Step 2: Start debugging!
The only thing left to do is to start the Factorio debugging session. If you have already selected the newly created run configuration you can simply press `Shift+F9` or the little green bug to start the session. If you want a more in-depth explanation the [jetrbains wiki](https://www.jetbrains.com/help/idea/starting-the-debugger-session.html) has you covered!

After you have successfully started the Factorio debug session you should see a toolbar at the bottom that looks similar to this:
![Factorio debug session toolbar showing a single line with the launch command sent to FMTK](https://github.com/sfybb/Intellij-Factoriomod-Debug/assets/129160899/fbf1c613-31b2-41f6-8b45-559815041aa9)
Now NodJs is waiting on you to connect your debugger of choice. Be aware that as soon as your debugger connects NodeJs will resume FMTK.

Note: Currently there exists a bug with parsing paths on windows - the error popup in the lower right corner can safety be ignored



