# Code
The project is organized into four main layers: _Application, Engine, Libs, Thirdparty_

## Application
This typically represents the executable project of the game. For `Open Tactica`, it includes the entire framework designed to run the Tactical RPG battles. An application can be directly dependent on ThirdParty, Libs or Engine layer without restriction. The code is located under [src/Apps/OpenTactica](https://github.com/Project-Tactics/Project-Tactics/tree/main/src/Apps/OpenTactica)

## Engine
The engine folder contains libraries that dictate how to utilize the internal libraries from `Libs`. For example, it includes a SceneSystem responsible for creating game characters, maps, and spawn effects. The engine libraries depend on one or more Libs. The code is located under [src/Engine](https://github.com/Project-Tactics/Project-Tactics/tree/main/src/Engine)

## Libs
This folder houses all the internal libraries intended for use by the engine. These libraries provide core functionalities and form the foundational layer of the project. The code is located under [src/Libs](https://github.com/Project-Tactics/Project-Tactics/tree/main/src/Libs)

## Thirdparty
The thirdparty folder includes libraries developed by others. These external libraries can be utilized by both the Libs and Engine folders. If possible, we aim to ensure all third-party libraries included are at least MIT compliant. Please review and adhere to the respective licenses of these libraries. The code is located under [thirdparty](https://github.com/Project-Tactics/Project-Tactics/tree/main/thirdparty)

![image](https://github.com/Project-Tactics/Project-Tactics/assets/7666672/e172091c-9129-4331-a1a1-1aaf54575729)

## Unit Testing
Unit test code is located under each target/project. For example, if you want to add unit test capabilities for the SceneSystem library, you would add a `Test` subfolder under [src/Engine/Scene](https://github.com/Project-Tactics/Project-Tactics/tree/main/src/Engine/Scene). The runnable unit test target, however, is located under the [src/Apps/ProjectTactics_UnitTests](https://github.com/Project-Tactics/Project-Tactics/tree/main/src/Apps/ProjectTactics_UnitTests) subfolder.

# Data
## WIP