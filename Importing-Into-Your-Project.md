Using the state machine framework in the your project is extremely simple!

1. Add the latest jar file (`state-machine-framework-<latest version>.jar`) and sources (`state-machine-framework-sources-<latest version>.jar`) from the [/build](https://github.com/FTC7393/state-machine-framework/tree/master/build) folder to the  _FTCRobotController/libs/_ folder in your project.
2. Add the file to the gradle build dependencies (inside  _build.gradle_ in the 'dependencies' section): `compile files('libs/state-machine-framework-<latest version>.jar')`
3. Rebuild the gradle project.

To get started on using the framework, you can see the page for the [[State]] interface.