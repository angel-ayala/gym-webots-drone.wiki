- The simulated scene comprises an outdoor land with a **flight area of $2.3 \times 2.3$ meters with $ meters high**, a [Crazyflie mini drone](https://www.bitcraze.io/products/crazyflie-2-1-plus), and a red barrel as the target object. At each episode, the agent starts at $(x=0, y=0, z=1)$.
- The **continuous observation space** is defined by 
$\mathcal{O}  =  \theta, \phi, \psi, \dot{\theta}, \dot{\phi}, \dot{\psi}, x, y, z, \dot{x}, \dot{y}, \dot{z}, \text{TS}_{1..6} $.
- The **continuous action space** represent the UAV velocities defined by $a = \{\dot{x}, \dot{y}, \dot{z}, \dot{\psi}\}$.
- The **reward function** penalizes the agent if the UAV does not move, goes outside the flight area, or trespasses the risk zone.
  On the contrary, the agent is highly rewarded if the UAV reaches a goal pose.

  $r_{\text{velocity}} = \frac{d_t - d_{t+1}}{\Delta t}$,

  $r_{\text{pose}} = r_{\text{distance}} + r_{\text{orientation}} + r_{\text{elevation}}$,

  $r_{\text{total}} = r_{\text{velocity}} + r_{\text{pose}} \times 0.1 + r_{\text{penalty}} + r_{\text{success}}$.