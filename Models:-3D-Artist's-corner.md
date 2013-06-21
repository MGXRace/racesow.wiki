Welcome to the 3D Artist's corner. Here you can learn about creating 3D models for qfuison.

_This page is still very much work in progress, and there seems to be little actual information on creating new 3D models and visual effects for qfusion_

***
# 1. File formats used
* The model formats more often used in qfusion development are: IQM (Inter-Quake Model Format), MD3 (for animated meshes) and LWO and ASE (for static meshes).

# 2. Creating a player model
The preferred format for qfusion is [IQM](http://lee.fov120.com/iqm/) A format that is also used by some other open-source games like Xonotic and Cube2 based games. So you might be able to use some documentation from these games too.
## 2.1. Tags
qfusion doesn't use specific bone names for things, but "tags" bones as tagmasks like this:
> tagmask "Bip01 R Hand" "tag_weapon" -2 0 0 // numbers mean offset forward, right and up

You can perfectly call "Bip01 R Hand" absolutely anything as long as you show it in the animation.cfg file.