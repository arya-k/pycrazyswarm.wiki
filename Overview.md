This package is designed to provide a simulation and machine learning framework that generalizes easily from simulation to real life. It uses code from [Crazyswarm](https://crazyswarm.readthedocs.io/en/latest/) and [Bitcraze](https://github.com/bitcraze/crazyflie-firmware) and builds an easy-to-use API for training.

This package was build based on the following principles:
 * The crazyflie firmware models the paths of the drones to a high degree of accuracy
 * I should adapt the crazy swarm API, since I can then use the same code in real life and in simulation
 * Using a position controller with small relative position commands is functionally equivalent to a peer pursuit controller.

The codebase takes the following structure:
```
pycrazyswarm
├── crazyenv
│   ├── cfsim
│   │   ├── cffirmware.i
│   │   ├── cffirmware.py
│   │   ├── _cffirmware.so
│   │   ├── cffirmware_wrap.c
│   │   ├── __init__.py
│   │   ├── Makefile
│   ├── env.py
│   ├── sim.py
│   └── vis
│       ├── crazyflie2.obj.gz
│       ├── visMatplotlib.py
│       └── visVispy.py
├── ppo.py
```

Code leveraging the API, i.e. our standard ML code, is placed in the master folder. All such code begins with `from crazyenv.env import HoverEnv`, which uses an OpenAI Env-style API

`cfsim` contains a compiled version of the firmware that runs onboard the drone, with python bindings provided by SWIG. `sim.py` apples an OOP approach to the problem, creating Crazyflie objects that communicate with the firmware as necessary. It also contains a Simulator class, which simply collects and communicates with multiple Crazyflies at once, and keeps track of the time stamp.

In the env class, we create an env modeled off of OpenAI's Env classes, with the same step, reset, render and close functions. We implement a lock-step control scheme, and compute our cost functions within this code. This code is significantly faster than the now-depreciated Gazebo version of our code - it runs at about 700x realtime (vs. Gazebo's 0.5x).

Finally, we implement two styles of Visualizer, using the Matplotlib and Vispy libraries. They simply provide a way to view that the physics engine is realistic, and that the policy functions are acting as expected.

`ppo.py` is a sample script, that aims to get the drone to hover at a height of 1m off of the ground, using Kl-min Proximal Policy Optimizations.