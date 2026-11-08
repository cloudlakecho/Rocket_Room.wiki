machine learning replacement for spacecraft guidance and control

Physics 

  <ul>

  Genesis - too big to show animation     
  Godela       
  PhysicsNeMo - Nvidia   
  Sora - OpenAI closed source   
  [Hamiltonian Neural Network](https://github.com/greydanus/hamiltonian-nn) - OpenAI Gym needed 2019     
  NeuroAnimator - Geoffrey Hinton 1998  

  ...
  so RNN or Transformer

  </ul> 

## Trajectory Prediction & Motion Planning Architectures

For vehicle guidance in complex, multi-agent traffic environments, models must predict surrounding actors and plan safe paths.   

### Trajectron++ / Multipath++:

Structure: Integrates Spatio-Temporal graphs with Recurrent Neural Networks (RNNs/LSTMs) or attention mechanisms.   
Function: Outputs probabilistic distributions of future agent behaviors, allowing the ego-vehicle's motion planner to evaluate risk profiles across different trajectory options.

## Reinforcement Learning (RL) & Deep Control Policies  

For low-level vehicle control (managing steering angle, acceleration, and braking dynamics under physical constraints), model-free and model-based RL are widely deployed.

### Deep Deterministic Policy Gradient (DDPG) & Soft Actor-Critic (SAC):

Structure: Actor-Critic architectures mapping continuous state spaces (speed, position, heading error, sensor arrays) to continuous action spaces (steering, throttle, braking).   
Function: Excels in path-tracking control (e.g., maintaining a precise centerline trajectory under varying friction coefficients or wind disturbances).