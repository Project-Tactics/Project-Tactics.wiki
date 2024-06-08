The project is organized into three main layers.
From top to bottom:
### **ENGINE**
The engine folder contains libraries that are more opinionated on how to use the internal libraries from libs. For example, it exposes a SceneSystem responsible for creating game characters, maps, and spawn effects. The engine libraries depend on one or more libs.
### **LIBS**
All the internal libraries intended for use by the engine. These libraries provide core functionalities and are the foundational layer of the project.
### **THIRDPARTY**
The thirdparty folder contains libraries developed by others. These external libraries can be used by both the libs and engine folders. We aim to ensure all third-party libraries included are at least MIT compliant. Please check and adhere to the respective licenses of these libraries.
