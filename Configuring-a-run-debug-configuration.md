This page shows you how to configure a run/debug configuration for this plugin.
If you don't know what that is, take a look at the [jetrbains wiki](https://www.jetbrains.com/help/idea/run-debug-configuration.html) that explains them in detail.

Note: this plugin does not automatically add your mod to the factorio mod folder, you have to do that yourself with for example symlinks.

## Required settings
In order to debug your code you will not only need a factorio installation but also an installation of [Factorio Modding Toolki (FMTK)](https://www.npmjs.com/package/factoriomod-debug) and [NodeJs](https://nodejs.org/) in order to execute FMTK.

![image](https://github.com/sfybb/Intellij-Factoriomod-Debug/assets/129160899/2c765004-8288-42b1-aad7-d4b62b225beb)

Adding a factorio installation or FMTK package is done by selecting the "Add..." element from the drop down or by clicking on the three dots "..." at the right side of the drop down and then on the "+" button.
This will open a file dialog in which you can select the folder containing a factorio installation or FMTk package.
A valid factorio installation directory must contain:
* The factorio executable (`./bin/x64/factorio` or `./bin/x64/factorio.exe`)
* The `base` and `core` mod (contained in the `data` directory)
* The runtime api description (`./doc-html/runtime-api.json`)
* The configuration file (`./config/config.ini`)
Instead of selecting the factorio installation directory you can also select the factorio executable but the same restrictions still apply.

A valid FMTK package must contain:
* A `package.json` file
* The file specified in the top-level json property `main` has to exist (usually this is `./dist/fmtk.js`)

For NodeJs the `node` executable is required.

## Additional Settings
At the moment only two additional settings exist:

![image](https://github.com/sfybb/Intellij-Factoriomod-Debug/assets/129160899/7730d174-4e03-470a-9c16-656ae4880d46)
1. Enable trace
2. NodeJs Arguments


### Enable trace
When enabled an additional tab showing the FMTK log file will be added.
Note: FMTK currently always runs in trace mode

### NodeJs Arguments
Arguments that should be passed to NodeJs separated by spaces (has no awareness of quotes).


***

Basic Example:

NodeJs Arguments: `--inspect-brk`

NodeJS call: `<path to NodeJs>` Arguments: [`--inspect-brk`, `<path to FMTK>`, `debug`, `<path to factorio installation>`]


***

Example with space:

NodeJs Arguments: `--inspect-brk --diagnostic-dir="C:\Dir with spaces\"`

NodeJS call:

`<path to NodeJs>` Arguments: [`--inspect-brk`, `--diagnostic-dir="C:\Dir `, `with `, `spaces\` `<path to FMTK>`, `debug`, `<path to factorio installation>`]

