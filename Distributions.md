# Laelaps Distributions
![Distros][distro_group]

Laelaps ROS distributions are managed by the <em>git</em> branch facilities on
github.com.

After a target distribution is feature complete and stable,
a release branch is created. Thereafter, only bug fixes will be applied
to the branch until end-of-life. 

The <em><b>master</b></em> branch has major development activity and can be
quite unstable. Using this branch is highly discouraged.

##### Contents
* [**List of Distributions**](https://github.com/roadnarrows-robotics/hekateros/wiki/Distributions#list-of-distributions)
* [**Mythology &amp; Dogs**](https://github.com/roadnarrows-robotics/hekateros/wiki/Distributions#mythology-dogs)

---

## List of Distributions
**Distro Logo** | **Distro** | **Status** | **Release Date** | **EOL Date**
  -----------   |   ------   |   ------   |   ------------   |   --------
![Balto][distro_balto] | **Balto** | Planned | June 2016 | June 2018 |
![Asta][distro_asta] | [**Asta**](https://github.com/roadnarrows-robotics/laelaps/wiki/distro_asta) | In Development | April 2016 | December 2016 |


## Mythology &amp; Dogs
<em>"Laelaps was a Greek mythological dog who never failed to catch what she was
hunting. In one version of Laelaps' origin, she was a gift from Zeus to Europa.
The hound was passed down to King Minos. Procris's husband, Cephalus, decided
to use the hound to hunt the Teumessian fox, a fox that could never be caught.
This was a paradox: a dog who always caught his prey versus a fox that could
never be caught. The chase went on until Zeus, perplexed by their contradictory
fates, turned both to stone and cast them into the stars as the constellations
Canis Major (Laelaps) and Canis Minor (the Teumessian fox)"</em> - Wikipedia

In the spirit of Laelaps, each stable release will be named after a famous dog,
either real or fiction.

### Laelaps &lt; 2.0

Asta is the first official software release of Laelaps.
It provides basic robotic functionality under ROS.


### Description
Asta is the very first Laelaps distribution. Basic robotic functionality was
the focus of development for this distribution. Features:
* Base line, real-time embedded software. 
* GitHub repositories.
* ROS catkin package structure.
* _**laelaps_control**_ ROS node.
* _**laelaps_panel**_ ROS node.
* _**laelaps_teleop**_ ROS node.
* _**xbox_360**_ ROS node.
* Boot-up scripts.
* Simple utilities.
* GStreamer camera support.

<!-- images -->
[distro_group]: https://github.com/roadnarrows-robotics/laelaps/wiki/images/distro/DogGroup.png
[distro_asta]: https://github.com/roadnarrows-robotics/laelaps/wiki/images/distro/DogAsta128.png
[distro_balto]: https://github.com/roadnarrows-robotics/laelaps/wiki/images/distro/DogBalto128.png
