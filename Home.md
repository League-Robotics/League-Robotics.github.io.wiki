# League Robotics Docs Hub

This wiki is the master directory of all League Robotics subsystem documentation.

## Subsystems

| Subsystem | Wiki | Hub Page |
|-----------|------|----------|
| [ROS Deploy](https://github.com/League-Robotics/ros-deploy/wiki) | ros-deploy | [Hub](https://robots.jointheleague.org/subsystems/ros-deploy/) |
| [AprilCam v2](https://github.com/League-Robotics/aprilcam/wiki) | aprilcam | [Hub](https://robots.jointheleague.org/subsystems/aprilcam/) |
| [FRC Code Scout](https://github.com/League-Robotics/frc-code-scout/wiki) | frc-code-scout | [Hub](https://robots.jointheleague.org/subsystems/frc-code-scout/) |
| [MB Deploy](https://github.com/Busboombot/mbdeploy/wiki) | mbdeploy | [Hub](https://robots.jointheleague.org/subsystems/mbdeploy/) |
| [Radio Robot](https://github.com/League-Robotics/radio-robot/wiki) | radio-robot | [Hub](https://robots.jointheleague.org/subsystems/radio-robot/) |
| [REV Hub Serial Protocol](https://github.com/League-Robotics/python-serial-hub-control/wiki) | python-serial-hub-control | [Hub](https://robots.jointheleague.org/subsystems/python-serial-hub-control/) |
| [micro:bit Radio Relay](https://github.com/League-Robotics/microbit-radio-relay/wiki) | microbit-radio-relay | [Hub](https://robots.jointheleague.org/subsystems/microbit-radio-relay/) |

## How it works

Documentation lives in each repo's **GitHub wiki**. The hub:
1. Clones each repo's wiki (at `{repo}.wiki.git`)
2. Reads each `.md` page's front matter and content
3. Renders everything via Jekyll to [robots.jointheleague.org](https://robots.jointheleague.org)

**To publish new docs:** see the [publishing instructions](https://robots.jointheleague.org/publishing/).

**To add a new subsystem:** edit [subsystems.yml](https://github.com/League-Robotics/League-Robotics.github.io/blob/master/subsystems.yml).

## Repo Registry

| Repo | Branch |
|------|--------|
| [League-Robotics/ros-deploy](https://github.com/League-Robotics/ros-deploy) | master |
| [League-Robotics/aprilcam](https://github.com/League-Robotics/aprilcam) | master |
| [League-Robotics/frc-code-scout](https://github.com/League-Robotics/frc-code-scout) | master |
| [Busboombot/mbdeploy](https://github.com/Busboombot/mbdeploy) | main |
| [League-Robotics/radio-robot](https://github.com/League-Robotics/radio-robot) | master |
| [League-Robotics/python-serial-hub-control](https://github.com/League-Robotics/python-serial-hub-control) | main |
| [League-Robotics/microbit-radio-relay](https://github.com/League-Robotics/microbit-radio-relay) | master |