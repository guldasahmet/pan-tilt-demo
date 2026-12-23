# Thermal camera • Pan-tilt tracking

A two-axis camera platform finds a hot target in live thermal video and turns to keep it centered. Detection, control and the browser interface run on a Jetson Orin Nano mounted on the moving head.

![Thermal view locked on a warm cup, next to a frame in which the platform turns to catch up with the cup](docs/assets/thermal-tracking.jpg)

*Left: locked on the cup ("KİLİT" means locked). Right: the cup moves quickly and the platform follows at its 45 °/s speed limit.*

![The platform follows a cup held low and then high](docs/assets/setup.jpg)

*The camera head tilts down and up with the cup.*

## Live tracking results

Measured on December 22, 2026 with real motors and a handheld cup of hot water, over 91 seconds of tracking. The thermal image is 640 × 480 at 25 FPS.

| Median distance from image center | Pan | Tilt |
| --- | ---: | ---: |
| Slow target, 0–3 °/s | 3.9 px | 3.4 px |
| Moderate target, 3–15 °/s | 13.2 px | 13.9 px |
| Fast target, above 15 °/s | 93 px | 74 px |

Most of the large errors occur when the motors reach their speed limit.

## Scope

The system is being developed for drone and bird tracking. It has been tested only with a hot cup indoors, not with flying targets. The target is currently selected by brightness, so another hot object can take over if the cup is lost.

The [Raspberry Pi drone and bird detection interface](https://github.com/guldasahmet/drone-bird-control-ui-demo) is a separate project with different hardware.

---

[Ahmet Güldaş](https://github.com/guldasahmet) · Spikedge internship, 2026. This case study includes demonstration images and observations. The source code and internal design remain private.
