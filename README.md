# Snow Surfer | Physics-Based Trick Engine

A side-scrolling physics simulation focused around mid-air angular momentum, rotation multipliers, dynamic terrain tracking, and stringent landing safety threshold vectors.

---

## 🕹️ Core Gameplay Loop
Control an extreme winter sports athlete launching off procedural alpine jump vectors. Players manage aerial rotation arrays to rack up point metrics while adjusting their landing trajectory to stay flush with downstream slope geometry.

---

## ⚡ Technical Engineering Features

* **Airborne Rotation Scoring Pipeline:** Programmed an analytical rotation tracking engine that continuously evaluates the player's transform coordinates mid-air. The script calculates angular displacement and increments scoring thresholds each time a full 360-degree flip is verified.
* **Dual-Axis Input Optimization:** Fully synchronized standard horizontal/vertical keyboard inputs directly with the player's core Rigidbody component, applying precise angular torque modifications on the fly.
* **Dynamic Speed Launchers:** Configured localized terrain nodes that independently override baseline limits to multiply rotational spin caps or boost forward kinetic launch vectors.
* **Geometric Inversion Fail State:** Built a continuous raycast head-to-ground layout check. If the player's collision mesh registers an inverted landing angle outside a safe angular window ($<30^\circ$ relative to slope), the engine halts operations and triggers an immediate game-over state.
* **State Selection Canvas:** Features an early-stage character toggle mechanism utilizing modular UI canvas layers to switch active skin parameters (e.g., Rex the T-Rex and Lily the Frog).

---

## 🛠️ Tech Stack & Architecture
* **Game Engine:** Unity Engine (2D Physics Vector Space)
* **Scripting Language:** C# Programming
* **Math Systems:** Quaternion Angular Transitions & Vector Mechanics
* **UI Architecture:** Unity Canvas Layout Engine
