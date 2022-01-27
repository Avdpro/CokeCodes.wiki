One of the charming thing of **node.js** is the **package system**. To extend system capabilities, CokeCodes also have a package system but there is some differences between CokeCodes and node.js package system:
### Install Location
node.js has a complex install location system for package. In CokeCodes, to simple and speed up the package search process, we use static install location.
CokeCodes packages have two install location option: **as a disk** or **in system lib**:
- When a package is installed **as a disk** it will create a new disk-dir at root path [-PkgName]. This install options is for applications.
- When a package is installed **in system lib**, it will be installed at `/coke/lib/[PkgName]/' dir
### Package Tag
While developing, packages can have a lot of versions, node.js version system cloud be kinda mess when your project depends on several packages and they depends on a same package but with different versions. All these versions will be load into memory.
To avoid package overload, CokeCodes package published with **tag**. 
- Several package versions can use same **tag** if they share exactly same features and APIs.
- When package upgrades with new feature and APIs, it should use a new **tag**
- If new tag can declare that it is compatible with old tag. So we may redirect the usage of old tag to new compatible tag
- Project imports packages can also include the tag information

