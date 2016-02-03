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

This module provides an interface to [PEL](http://federicocp.bitbucket.org/pel/index.html) to perform object recognition and pose estimation directly on the processed stream of point clouds. In order for PEL to correctly recognize objects a database of poses must be present in the `database` folder of PaCMaN Vision, the standard _PaCMaN Ikea Object Database_ is already downloaded and unpacked into that folder for you, during the build process of PaCMaN Vision.

Estimator Module clusters object based on Euclidean point distance, thus objects cannot be too "near" or they would be clustered as a single object, likely ending in a failed pose estimation. The clustering tolerance parameter controls the maximum distance above which two group of points are considered two distinct clusters.

For each cluster found, Estimator runs a PEL progressive bisection algorithm, trying to estimate its pose. If it succeeds a green marker, representing the object mesh, is correctly aligned on the scene and it is published on PaCMaN Vision marker topics. Also its 6DOF pose with respect to the camera is broadcasted on ROS Tf topic.
The options "publish markers" and "broadcast tf" control if the module needs to perform these two things or not.

Other options which control PEL algorithm behavior can be read in detail on the PEL wiki pages, in most scenarios the default parameters are just fine.

Once running, Estimator module starts a pose estimation only when the user call the service `/pacman_vision/estimator/estimate` or when he clicks the Gui button (which calls the service for you).
 
### Tracker Module
![Tracker Module](https://cloud.githubusercontent.com/assets/1950251/12723311/2b50ad90-c909-11e5-9040-233b1cf22a83.gif)

___

| Estimator Module Summary |  | PACV_BUILD_RECOGNITION=1 |
|:-- | :--: | --: |
| /pacman_vision/estimator/estimate | __service__ | Start a pose estimation procedure on last available frame of precessed scene.|
| /pacman_vision/markers | __topic__ | Rviz Marker Array containing meshes of estimated objects, in green. |
| _object poses_ | __Tf__ | Broadcast poses of estimated objects with respect to the camera frame. |
| | __dependency__ | Pose Estimation Library (PEL) |