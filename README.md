# Flowde: simulation demo

A home robot that tidies the kitchen. **It only exists in simulation for now.**

> **This is a showcase, not an open source release.** It holds a video and results. The code is private.

<p align="center"><img src="media/flowde-simulation.gif" width="300" alt="The simulated robot clearing a table, pouring and picking things up"></p>

<p align="center"><a href="media/flowde-simulation.mp4">Watch the full video (26 s, in French)</a> · <a href="https://flowde.web.app">flowde.web.app</a></p>

The movements come from the simulator (MuJoCo) and the decor was added at render time. The film opens on the raw simulator view.

## Results

Each test ran on homes the robot had never seen. A trial counts only if everything is finished.

| Test (56 household tasks) | Successful trials | Conditions |
| --- | --- | --- |
| Standard | 1,102 / 1,120 (98.4%) | Objects recognised perfectly |
| With recognition errors | 540 / 560 (96.4%) | Weaker motors, noisy sensors, falls not allowed |
| Hardest | 254 / 280 (90.7%) | Real plates, wet or slippery objects that break, low-cost motors |

One longer kitchen mission with real dishware is still weaker: 16 / 20 in the last run.

## Limits

- **No real robot has been tested.** Expect lower results in the real world.
- Movements are programmed, not learned.
- No people or pets in these tests.
- The humanoid look on the website is an AI-generated concept. The robot in this video is the one that was simulated.

## Next step

A first physical prototype.

## Credits

Built by [@felix-stlt](https://github.com/felix-stlt) with the help of AI tools. Simulated with [MuJoCo](https://mujoco.org). An earlier version used the open source [XLeRobot](https://github.com/Vector-Wangel/XLeRobot) geometry (Apache 2.0).

Video and images © 2026 Flowde. All rights reserved.
