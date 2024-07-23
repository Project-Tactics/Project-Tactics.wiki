## How to Build
### Generate solution/project
```bash
git clone https://github.com/Project-Tactics/Project-Tactics.git
cd Project-Tactics
git submodule update --init --recursive
cmake -G "Visual Studio 17 2022" -A x64 -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CONFIGURATION_TYPES=Debug -S ./ -B ./build
```
### Build
```bash
cmake --build ./build --config Debug
```
### Run Samples App
```
cd .\build\src\Apps\Samples\Debug
.\OpenTactica.exe
```
### Run Game
```
cd .\build\src\Apps\OpenTactica\Debug
.\OpenTactica.exe
```
### Run Unit Tests
```
ctest --output-on-failure --test-dir .\build\src\Apps\
```