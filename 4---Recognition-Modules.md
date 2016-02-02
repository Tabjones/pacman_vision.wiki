___

Recognition Modules provide two additional modules for object recognition, pose estimation and 3D object tracking from the processed cloud stream. These are the `Estimator Module` and the `Tracker Module`.

To enable both you have to set the CMake variable
```
    PACV_BUILD_RECOGNITION
```
to `1` from the top-level CMakeLists.txt or by passing `-DPACV_BUILD_RECOGNITION=1` to CMake command line.

These two Modules require an additional dependency: [Pose Estimation Library (PEL)](https://github.com/Tabjones/Pose-Estimation-Library), to install it follow the next Section.

## Pose Estimation Library (PEL)
PaCMaN Vision uses PEL to perform online pose estimation of objects and
tracking, this works via a database of known object poses, which PaCMaN Vision build process already downloads for you. The database contains some `Ikea kitchen objects` like mugs and containers, however if you want to use or create a different database you are encouraged to read [PEL wiki pages](http://federicocp.bitbucket.org/pel/index.html).

To install PEL just clone it into your catkin workspace and let it build along side your workspace with `catkin build`:

```
roscd && cd ../src
git clone https://github.com/Tabjones/Pose-Estimation-Library pel
cd ..
catkin build
```
_Note_ To be able to build PEL into the catkin workspace you __have to__ use `catkin build` command from
`catkin_tools` package, `catkin_make` won't be able to handle a pure CMake package like PEL.

If you don't want to use `catkin_tools` you must install PEL into the system, for example into `/usr/local`
prefix. Instructions on how to do it are found on [PEL project page](https://github.com/Tabjones/Pose-Estimation-Library).

## [Asus Scanner Models](https://github.com/pacman-project/pacman-object-database)
You will also need this package at runtime, because it provides the meshes of the objects you are identifying/tracking, and PaCMaN Vision expects to find those meshes.

Just clone the package into your catkin workspace to fulfill this dependency.

### Estimator Module
![Estimator Module](https://cloud.githubusercontent.com/assets/1950251/12723307/275b07d0-c909-11e5-9f82-cdb524847532.png)
### Tracker Module
![Tracker Module](https://cloud.githubusercontent.com/assets/1950251/12723311/2b50ad90-c909-11e5-9040-233b1cf22a83.gif)

___