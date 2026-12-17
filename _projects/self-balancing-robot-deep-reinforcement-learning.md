---
title: "Deploying Deep Reinforcement Learning on a Low-Cost Self-Balancing Robot"
date: 2026-12-17
category: Personal Projects
summary: "Building a self-balancing robot for under S$20, training a SAC policy in MuJoCo, and deploying deep reinforcement learning on an ESP32 at 100 Hz."
description: "Building a self-balancing robot for under S$20, training a SAC policy in MuJoCo, and deploying deep reinforcement learning on an ESP32 at 100 Hz."
cover_image: /assets/images/projects/self-balancing-robot/p09-robot-and-simulation-cover.webp
cover_image_alt: "Physical pink ESP32 self-balancing robot held in front of a laptop displaying its MuJoCo simulation model"
social_image_alt: "Physical pink ESP32 self-balancing robot held in front of a laptop displaying its MuJoCo simulation model"
linkedin_video_embed_url: "https://www.linkedin.com/embed/feed/update/urn:li:activity:7536000544444739584?compact=true"
linkedin_video_url: "https://www.linkedin.com/posts/kaitkj_robotics-reinforcementlearning-mujoco-activity-7536000544444739584-OvE7"
tags: [Mechanical Design, Robotics, Reinforcement Learning, AI, ESP32]
permalink: /projects/self-balancing-robot-deep-reinforcement-learning/
---

## Part 1: Building the Foundation

### 1. Why I Started This Project

I've always been interested in robotics, particularly the combination of mechanical design, electronics and software that goes into making a robot move and interact with the physical world. I even built an outdoor cleaning robot as my capstone project, working as part of a seven-member team.

With the growing accessibility of open-source robotics tools and machine learning frameworks that I come across online (ahem, mostly from doomscrolling, ahem), I started wondering whether I could experience some of the latest developments in robotics R&D using nothing more than a box of electronic scraps, a 3D printer and a decent laptop.

Reinforcement learning (RL) was what caught my attention. Rather than explicitly programming every action, we define an environment, give the agent a set of possible actions and a reward function, and let it learn through repeated interactions with the environment.

I was especially interested in deep reinforcement learning, where neural networks are used to approximate the agent's policy and value functions. This makes it possible to tackle more complex control problems, including continuous motor control.

We often see these applications developed using high-end computers, industrial robots or complicated hardware setups. I wanted to see how much of the complete workflow I could achieve using affordable, readily available components and open-source software.

The project would involve building the robot, getting it to balance using a conventional controller, training a reinforcement learning agent in simulation, and eventually deploying the trained policy onto an ESP32 microcontroller.

Can a deep RL agent learn to balance a two-wheeled robot in simulation?

### 2. Building a Two-Wheeled Self-Balancing Robot

A Two-Wheeled Self-Balancing Robot (TWSBR) is essentially an inverted pendulum mounted on a pair of motorised wheels.

Unlike a conventional four-wheeled robot, it cannot remain upright on its own. Its centre of mass sits above the wheel axle, making it inherently unstable. If the robot starts leaning forward, the wheels need to move forward to bring the base underneath its centre of mass. The same applies when it leans backwards.

This needs to happen continuously. Even a small delay in sensing or motor response can cause the robot to lose its balance.

For the hardware, we'll be using the following components:

- ESP32 development board as the main controller
- MPU6050 IMU for measuring acceleration and angular velocity
- 2 x TT geared DC motors with wheels
- TB6612FNG motor driver module
- 2 x 18650 lithium-ion cells with a battery holder
- LM2596 buck converter for voltage regulation
- 3D-printed chassis
- Capacitors for electrical noise suppression

<figure class="project-figure">
  <a href="{{ '/assets/images/projects/self-balancing-robot/p01-components.webp' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/projects/self-balancing-robot/p01-components.webp' | relative_url }}" alt="Two TT geared motors, an ESP32 development board, a buck converter, an IMU and a motor driver laid out on a workbench" width="2048" height="1538" loading="lazy" decoding="async">
  </a>
  <figcaption>The main electronic and drive components for the low-cost robot.</figcaption>
</figure>

The MPU6050 provides the motion data needed to estimate the robot's tilt angle and angular velocity. The ESP32 processes these readings and calculates the motor commands, which are sent through the TB6612FNG motor driver.

<figure class="project-figure">
  <a href="{{ '/assets/images/projects/self-balancing-robot/p02-onshape-cad.webp' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/projects/self-balancing-robot/p02-onshape-cad.webp' | relative_url }}" alt="Onshape CAD assembly of the two-wheeled robot showing the chassis, wheel placement, battery holder and electronics" width="2048" height="1092" loading="lazy" decoding="async">
  </a>
  <figcaption>The robot assembly designed in Onshape.</figcaption>
</figure>

The chassis was designed and 3D-printed, keeping the overall mechanical assembly relatively straightforward. There are no wheel encoders in this build, so the controller does not directly measure wheel rotation or speed.

<div class="project-figure-grid">
<figure class="project-figure">
  <a href="{{ '/assets/images/projects/self-balancing-robot/p03-printed-chassis.webp' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/projects/self-balancing-robot/p03-printed-chassis.webp' | relative_url }}" alt="Pink 3D-printed chassis and separate electronics mounting plate on a workbench" width="1538" height="2048" loading="lazy" decoding="async">
  </a>
  <figcaption>The 3D-printed chassis and electronics mounting plate before assembly.</figcaption>
</figure>
<figure class="project-figure">
  <a href="{{ '/assets/images/projects/self-balancing-robot/p04-front-assembly.webp' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/projects/self-balancing-robot/p04-front-assembly.webp' | relative_url }}" alt="Front of the assembled pink robot with two wheels, yellow geared motors, an ESP32 board and a buck converter" width="1538" height="2048" loading="lazy" decoding="async">
  </a>
  <figcaption>The front assembly with the ESP32, motors and voltage regulator mounted.</figcaption>
</figure>
</div>

One of the objectives was to see just how little hardware was needed to get a working platform. The entire robot can be built for under S$20, making it a relatively accessible project for anyone interested in experimenting with robotics and control systems.

<div class="project-figure-grid">
<figure class="project-figure">
  <a href="{{ '/assets/images/projects/self-balancing-robot/p05-rear-wiring.webp' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/projects/self-balancing-robot/p05-rear-wiring.webp' | relative_url }}" alt="Rear of the robot showing the battery holder, jumper wiring and lever connectors inside the pink chassis" width="1538" height="2048" loading="lazy" decoding="async">
  </a>
  <figcaption>The rear wiring and battery arrangement.</figcaption>
</figure>
<figure class="project-figure">
  <a href="{{ '/assets/images/projects/self-balancing-robot/p06-bench-testing.webp' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/projects/self-balancing-robot/p06-bench-testing.webp' | relative_url }}" alt="Partly assembled self-balancing robot beside a Fluke multimeter and test leads on the workbench" width="2048" height="1536" loading="lazy" decoding="async">
  </a>
  <figcaption>Bench testing during the hardware build.</figcaption>
</figure>
</div>

### 3. Getting the Robot to Balance with PID

Before introducing reinforcement learning, I first needed a working robot. The natural starting point was a conventional PID controller.

PID stands for Proportional, Integral and Derivative. It is a widely used feedback control method that calculates a control output based on the difference between a desired target and the measured state of a system.

For this robot, the target is an upright position. The controller measures the robot's tilt angle and calculates how much motor output is needed to bring it back towards the target.

The three terms serve different purposes:

- **Proportional (P):** Responds to the current tilt error. The further the robot leans away from its target, the stronger the correction.
- **Integral (I):** Accumulates past error to compensate for persistent offsets.
- **Derivative (D):** Responds to how quickly the error is changing, helping to dampen the robot's movement.

In practice, getting a self-balancing robot to work is not simply a matter of choosing three values. The controller depends heavily on accurate sensor readings and the response characteristics of the motors and mechanical assembly.

The MPU6050 provides both accelerometer and gyroscope readings. Accelerometer measurements can be used to estimate tilt relative to gravity, but they are affected by movement and vibration. Gyroscope measurements provide angular velocity, which is responsive to motion but gradually accumulate integration error.

To combine their strengths, I implemented a complementary filter. This combines the accelerometer-based angle estimate with the integrated gyroscope reading to produce a more stable tilt estimate.

The PID gains can then be adjusted through a web interface hosted by the ESP32, allowing the robot's response to be tuned without repeatedly modifying and uploading the firmware.

<figure class="project-figure">
  <a href="{{ '/assets/images/projects/self-balancing-robot/p07-pid-dashboard.webp' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/projects/self-balancing-robot/p07-pid-dashboard.webp' | relative_url }}" alt="ESP32 Balance Bot web dashboard with angle telemetry, motor PWM graph and adjustable proportional, integral and derivative gains" width="1054" height="1556" loading="lazy" decoding="async">
  </a>
  <figcaption>The ESP32-hosted web interface for PID tuning and telemetry.</figcaption>
</figure>

After tuning, I was able to get the robot to balance. It could also recover from disturbances reasonably well, although there was still some motor chatter and forward drift.

There were also mechanical limitations, including gearbox backlash and the lack of wheel-speed feedback. These would become relevant later when evaluating the reinforcement learning policy.

At this point, I had a working self-balancing robot and a conventional controller to serve as a baseline. The hardware was ready. Now it was time to see whether a reinforcement learning agent could learn to control it.

## Part 2: Teaching the Robot in Simulation

### 4. Bringing Reinforcement Learning into the Picture

With the robot working with PID, it was time for the main show.

Instead of writing a set of rules to determine how much the motors should turn, I wanted to see if a neural network could learn the control policy through trial and error.

In reinforcement learning, we have two main components: an agent and an environment. The agent observes the environment, takes an action, and receives feedback in the form of a reward. It repeats this process, gradually learning which actions lead to better outcomes.

Think of it like learning to play badminton. Instead of being given a fixed set of instructions for every possible situation, you learn by playing rallies. You observe where the shuttlecock goes, decide how to respond, and learn from whether your shots are successful.

For this project, the agent is the controller, while the environment consists of the robot and its surroundings. The agent observes the robot's movement, decides how much motor output to apply, and receives a reward based on how well it performs.

There are several reinforcement learning algorithms available, each suited to different types of problems. For this project, I chose Soft Actor-Critic (SAC).

SAC is an off-policy, model-free reinforcement learning algorithm designed for continuous control problems. This makes it suitable for our robot, where the motor command is a continuous value rather than a simple choice between a few predefined actions.

The algorithm uses an actor network and two critic networks. The actor learns the policy that maps observations to actions, while the critics evaluate how good those actions are. SAC also includes an entropy term, which encourages the agent to explore different actions instead of settling too quickly on one behaviour.

Being off-policy also means that it can reuse previously collected experiences during training, rather than relying only on the latest interactions.

I also came across Shawn Hymel's two-wheeled self-balancing robot reinforcement learning project. It was a useful reference for understanding how RL could be applied to this type of robot. One difference was the training setup. Shawn used cloud compute to reduce training time, whereas I wanted to see how far I could get using my own laptop.

I trained the model locally on a MacBook Air M4. Training took approximately one to two hours using a single CPU core. There may be room to improve this further by making better use of the four performance cores, but even without that optimisation, the training time was manageable for a hobby project.

The important part was that I could go through the complete process locally: build the simulation, train the agent, export the learned policy and eventually run it on the ESP32.

### 5. Building the Simulation Environment

Before the agent could learn anything, I needed to build a virtual version of the robot.

This is where simulation becomes important. Training a robot directly on physical hardware would mean repeatedly allowing it to fall, recover and try again. Apart from being painfully slow, it would also put unnecessary stress on the motors, gears and chassis.

A simulator allows us to run these experiments without physically damaging anything. More importantly, it lets us collect a large amount of training experience in a relatively short time.

I used three main tools for the training environment:

#### MuJoCo – The badminton court

MuJoCo is the physics engine used to simulate the robot's mechanical behaviour. It handles the physical interactions between the robot and its environment, including gravity, collisions and friction.

Think of MuJoCo as the badminton court. It defines the physical playing environment, including the surface and how objects interact with it. In our case, it determines how the robot moves, how the wheels interact with the floor and how the robot responds to gravity.

I first measured the physical robot, including its dimensions, mass and other relevant properties. I also took photographs of the assembly and used Claude to help generate the MuJoCo XML model based on these measurements and images.

This gave me a starting point for the virtual robot, including its chassis, wheels and motors. I then loaded the model into MuJoCo and performed some sanity checks to make sure the basic physical behaviour was reasonable.

Of course, this was not a perfect digital twin of the physical robot. There would still be differences in mechanical properties, motor response, friction and sensor behaviour. But it was a starting point that could be improved through testing.

#### Gymnasium – The rules and referee

Having a court is not enough. We also need rules to define how the game is played, how points are scored and when a rally ends.

This is where Gymnasium comes in. It provides the environment interface used by the training algorithm. I implemented the custom environment to define the observation space, action space, reward function, episode termination and domain randomization.

Using the badminton analogy:

- **Observation space:** What the player can see, such as where the shuttlecock is.
- **Action space:** What the player can do, such as moving and swinging the racket.
- **Reward function:** Whether the player makes a good play and scores a point.
- **Episode termination:** When the rally ends, such as when the shuttlecock lands out or touches the net.

For our robot, these translate into what the agent can sense, how it controls the motors, what behaviour earns a reward and what conditions cause an episode to end.

#### Stable-Baselines3 – The training programme

Finally, we need someone to help the player improve. Stable-Baselines3 provides the SAC implementation and training loop. It handles the neural networks, learning updates and interaction with the Gymnasium environment.

Think of it as the training programme that helps the player learn from each rally. It reviews the experience collected, adjusts the player's strategy and sends it back to practise.

The training code is written in Python, with PyTorch handling the neural network operations.

Putting these tools together gives us the complete training setup: MuJoCo provides the physical playing environment, Gymnasium defines the rules, and Stable-Baselines3 trains the agent through repeated practice.

### 6. Defining What the Agent Sees, Does and Wants

Now that we have our virtual court and rules, we need to define how our player actually plays the game.

Just like in badminton, we need to decide what information is available to the player, what actions they can take and how we evaluate their performance. For the robot, these are the observation space, action space and reward function.

#### Observation: What the agent sees

The physical robot uses an MPU6050 IMU to estimate its movement. Our simulation will also provide the agent with this information. We can additionally give the policy some history of previous readings and actions, allowing it to keep track of how the robot has been behaving.

The policy receives a total of 12 input values.

The first nine values come from three frames of sensor and action history. Each frame contains:

- Pitch angle, taken from the complementary filter
- Pitch rate, taken from the bias-corrected gyroscope Y-axis
- The previous motor action, scaled between -1 and 1

The three frames consist of the current reading and the two preceding readings. At a policy frequency of 100 Hz, this gives the agent a history spanning 20 ms.

The remaining three inputs provide longer-term information:

- A running average of the motor action over 0.8 seconds
- A running average of the motor action over 3 seconds
- A running average of the pitch angle over 1.5 seconds, divided by 0.1

All 12 inputs are clipped to a range of ±10 before being passed into the neural network.

Giving the agent a history of its previous readings and actions can potentially allow the policy to infer some of the robot's movement and compensate for its drift. They are not actual wheel-speed measurements, but they give the policy more information to work with.

#### Action: What the agent controls

In badminton, a player can move around the court and swing their racket to return the shuttlecock. For our robot, the action is much simpler: the policy controls the motor output.

The action space is deliberately simple. The policy outputs a single continuous motor command, which is converted into a duty value and sent to both motors.

The firmware handles the motor direction signs, so the policy does not need to generate separate commands for the left and right motors.

The policy runs at 100 Hz, meaning it makes a new control decision every 10 milliseconds.

#### Reward: What the agent wants

In badminton, the objective is to score points by returning the shuttlecock successfully to the opponent's side. In reinforcement learning, we define a similar scoring system through the reward function.

The reward function tells the agent what good and bad behaviour looks like.

For this project, the objectives are straightforward:

- Staying upright earns positive reward
- Drifting away from the desired position incurs a penalty
- Jerky changes in motor output incur a penalty
- Falling terminates the episode

The reward function is important because the agent will try to maximise whatever we choose to reward. If we only reward it for staying upright, it may learn to balance while continuously moving away from its starting position.

By including penalties for drifting and sudden motor changes, we encourage the agent to find a more controlled and stable behaviour.

### 7. Making the Simulation More Realistic with Domain Randomization

Having a virtual badminton court and a player that knows the rules is one thing. Getting that player to perform well under different playing conditions is another.

Imagine training on the same court every day, with the same lighting, floor condition and shuttlecock. When you eventually play somewhere else, the conditions may be different. The floor might be more slippery, the lighting might be poor, or the shuttlecock might behave differently.

The same problem applies to our robot. The simulator will never perfectly reproduce every detail of the real hardware. Small differences in friction, motor response, sensor readings and control timing can all affect how the robot behaves.

This is commonly known as the sim-to-real gap.

One way to address this is through domain randomization. Instead of training the agent on one fixed virtual robot, we introduce variations to the simulation across different training episodes.

For example, the agent may encounter a heavier robot in one episode, a more slippery floor in another, or a weaker motor with additional control delay in the next.

For my setup, I randomized several groups of parameters:

#### IMU and sensor behaviour

- Sensor noise and bias
- Axis and sign handling
- Angle offset
- Filter delay

The real robot's upright angle is not necessarily the same as the simulation's zero-degree reference. In my setup, the physical upright reference can differ by around 1–3°.

#### Motor and actuator behaviour

- Motor strength and differences between the two motors
- Motor deadband and starting friction
- Battery voltage variation
- Gearbox backlash and mechanical slop

One particularly important detail was the difference between getting a motor to start turning and keeping it moving. On my hardware, the motor needs approximately 53 duty to start moving, while around 37 duty is needed to keep it moving. This kind of behaviour is not always captured by a simple motor model.

#### Mechanical and environmental behaviour

- Robot mass
- Centre-of-gravity height
- Wheel and floor friction

#### Control timing and starting conditions

- Control latency
- Policy timing

The idea is to expose the agent to a range of possible conditions during training, rather than letting it become too dependent on one idealized simulation.

This does not guarantee that the policy will work perfectly on the real robot. Domain randomization only helps with the variations that we have chosen to model. If the real hardware behaves differently in ways that the simulation does not account for, the policy can still fail.

Nevertheless, it gives us a way to make the learned policy more robust before moving on to physical testing.

With the simulation, observation space, action space, reward function and randomization in place, the training environment was ready. Now came the interesting part: watching the agent learn, and finding out what happens when things don't go according to plan.

## Part 3: Training, Deployment and Reality

### 8. Four Training Runs and What Went Wrong

With the environment ready, it was time to train the agent. I trained the SAC policy for approximately 2 million timesteps, gradually exposing it to the variations introduced through domain randomization.

<figure class="project-figure">
  <a href="{{ '/assets/images/projects/self-balancing-robot/p08-tensorboard-training.webp' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/projects/self-balancing-robot/p08-tensorboard-training.webp' | relative_url }}" alt="TensorBoard dashboard showing curriculum randomization, evaluation episode length and mean reward during SAC training" width="2048" height="1055" loading="lazy" decoding="async">
  </a>
  <figcaption>TensorBoard tracking the training curriculum and evaluation results.</figcaption>
</figure>

Watching the agent learn in simulation was quite interesting. At the beginning, it would fall almost immediately. As training progressed, it started to wobble around its balance point and occasionally managed to stay upright for longer. Eventually, the policy learned to balance for extended periods.

But getting a robot to balance in simulation is one thing. Getting it to work on the physical hardware is another.

It took four training runs before I arrived at a policy that could reasonably transfer to the real robot.

#### Run 1: A mistake in the simulation

The first run was ultimately a dead end. After investigating the simulation model, I discovered that I had modelled the IMU using the wrong axis.

This meant that the agent was learning from sensor information that did not correctly represent the physical robot. Even if the training appeared to be progressing, the underlying model was not behaving as intended.

#### Run 2: It balances, but it chatters

After correcting the axis issue, the second policy managed to balance on the physical robot for approximately 1.5 to 20 seconds.

That was encouraging, but there were two obvious problems.

First, the robot consistently drifted forward by around 1–3 metres. Second, the motors produced a noticeable chatter at approximately 13 Hz.

Interestingly, the chatter was not apparent in the simulation. This suggested that there were still differences between the simulated and physical hardware that the model had not captured accurately.

Possible contributors included the difference between motor starting friction and running friction, gearbox backlash, mechanical slop, and delays in the sensor and control loop. I could not attribute the chatter to any single factor, but it highlighted how much small hardware imperfections can affect the behaviour of a learned controller.

#### Run 3: A step backwards

I made further adjustments and trained a third policy. However, the physical result was worse. The robot could only balance for less than four seconds.

At this point, it was clear that getting a policy to train successfully in simulation did not necessarily mean it would transfer well to the real robot.

There are several possible areas to investigate when this happens, including differences in the simulation model, the observations passed into the policy, action scaling and how the trained model is deployed. Training variability could also play a part.

I did not have enough evidence to identify one definitive cause for this run, but it reinforced the importance of checking the entire pipeline, not just the training reward.

#### Run 4: A policy that finally transfers

The fourth run produced the final policy used in this project.

It was able to balance on the physical robot without any obvious disturbance, and the motor chatter was considerably less pronounced than in the earlier attempts. However, the forward drift remained.

It was not a perfect result, but it was a meaningful milestone. The agent had learned a balancing behaviour in simulation and could reproduce it on a robot built from inexpensive components.

More importantly, the four runs showed me that sim-to-real transfer is not simply a matter of training for longer or achieving a higher reward. The quality of the simulation, the observations, the control implementation and the physical hardware all matter.

### 9. Deploying the Policy onto the ESP32

Once I had a policy that could work on the physical robot, the next challenge was getting it onto the ESP32.

During training, SAC uses an actor network and two critic networks. The actor learns which action to take, while the critics estimate how good those actions are. For deployment, we only need the actor network. The critics are part of the training process and are not required to make control decisions.

The actor is a relatively small multilayer perceptron (MLP), with two hidden layers of 64 neurons each. Its weights are stored as 32-bit floating-point values, with a model size of approximately 20 KB.

I exported the trained weights and implemented the neural network inference directly in C++ on the ESP32. There is no PyTorch runtime on the microcontroller. Instead, the firmware performs the matrix multiplications and activation functions needed to produce the policy output.

The control loop runs at 100 Hz, giving the policy a 10 ms window to process the sensor readings and produce a new motor command.

The deployment pipeline is relatively straightforward:

1. Read the MPU6050 sensor values.
2. Calculate the pitch angle and pitch rate.
3. Assemble the 12 inputs expected by the policy.
4. Run the neural network inference.
5. Convert the output into a motor duty command.
6. Send the command to the motor driver.

The policy outputs a single continuous action between -1 and 1. The firmware scales this value into a motor duty command using `round(action × 180)`. The motor direction signs are handled separately in the firmware.

There is also a safety cutoff that disables the motors when the robot tilts beyond a defined threshold. This prevents the controller from continuing to drive the motors when the robot has already fallen too far to recover.

One other detail worth mentioning is the target angle. The policy was trained around a zero-degree reference in simulation, but the physical robot does not necessarily balance at exactly zero degrees according to the sensor readings. In the firmware, I account for this using a target angle of -1.5°.

With the model running directly on the ESP32, the robot no longer needs a laptop or external computer to make control decisions. The entire sensing, inference and motor-control loop runs locally on the microcontroller.

<figure class="project-figure">
  <a href="{{ '/assets/images/projects/self-balancing-robot/p09-robot-and-simulation.webp' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/projects/self-balancing-robot/p09-robot-and-simulation.webp' | relative_url }}" alt="Physical pink ESP32 self-balancing robot held in front of a laptop displaying its MuJoCo simulation model" width="1538" height="2048" loading="lazy" decoding="async">
  </a>
  <figcaption>The physical robot alongside its MuJoCo simulation model.</figcaption>
</figure>

### 10. Sim-to-Real: Putting the Policy on the Physical Robot

So, how did the final policy actually perform?

The result was mixed, but encouraging.

Without any external disturbance, the robot could remain upright for a reasonable period. The motor chatter was also noticeably lower than what I had experienced with the earlier policies.

However, when comparing it against my PID implementation, the SAC controller was not necessarily better.

The PID controller was more capable of recovering from pushes and disturbances, while the SAC policy struggled more when the robot was knocked away from its balance point. On the other hand, the PID controller exhibited more motor chatter.

The forward drift was another limitation that remained unresolved.

One likely contributing factor is the lack of wheel encoders. The policy receives pitch angle, pitch rate and previous motor actions, along with longer-term averages of these values. These inputs provide some information about the robot's behaviour, but they are not direct measurements of wheel position or velocity.

Without actual wheel-speed feedback, the agent has limited information about how far or how fast the robot is moving across the floor. It can learn to compensate for some drift through the information available to it, but this is not the same as having a dedicated velocity measurement.

There is also the difference between the simulation's balance reference and the physical robot's actual upright position. Even a small offset can influence the controller's behaviour over time.

Still, getting the policy to run on the ESP32 and balance a physical robot was the main objective. It demonstrated that a relatively small neural network, trained on a laptop, could be deployed on an inexpensive microcontroller and perform a real-time control task.

<figure class="project-figure">
  <a href="{{ '/assets/images/projects/self-balancing-robot/p10-rl-dashboard.webp' | relative_url }}" target="_blank" rel="noopener">
    <img src="{{ '/assets/images/projects/self-balancing-robot/p10-rl-dashboard.webp' | relative_url }}" alt="ESP32 Balance Bot dashboard in reinforcement-learning mode displaying SAC run 4 telemetry and policy action values" width="1076" height="1410" loading="lazy" decoding="async">
  </a>
  <figcaption>The ESP32 web interface running the SAC policy from training run 4.</figcaption>
</figure>

### 11. What I Learned and Where to Go Next

#### 1. Simulation quality matters

A simulator does not need to be a perfect digital twin, but it needs to represent the important physical behaviour of the real system. Incorrect sensor axes, motor characteristics or mechanical assumptions can lead the agent to learn behaviours that do not transfer.

#### 2. Reward design is only part of the problem

It is tempting to focus on tuning the reward function and training for more timesteps. But a good reward function cannot compensate for incorrect observations or a simulation that does not represent the real hardware.

#### 3. Domain randomization helps, but it is not a guarantee

Introducing variations in sensor readings, motor behaviour and mechanical properties helped make the training environment less idealized. However, the results still depended on how accurately those variations represented the real robot.

#### 4. Small models can do useful work on microcontrollers

One of the more interesting outcomes was being able to run the trained policy directly on an ESP32. The model was small enough to fit comfortably on the microcontroller, and the 100 Hz control loop made real-time inference practical.

#### 5. The sim-to-real gap is where things get tricky

Getting a policy to work in simulation is only one milestone. The real learning comes from comparing its behaviour against the physical system, identifying what the simulation missed and improving the next iteration.

There are several things I noticed that can improve my results:

- **Wheel encoders:** Add wheel-speed feedback to give the agent a better understanding of its movement and help address the forward drift.
- **Improved simulation:** Refine the MuJoCo model using observations from the physical robot, especially around sensor and actuator behaviour.
- **More challenging tasks:** Once the robot can balance more reliably, explore disturbance recovery and basic movement control.

The project is far from a perfect demonstration of reinforcement learning. The PID controller still has advantages, and the final SAC policy has limitations that I would like to address.

But I set out to build a self-balancing robot under S$20, train a deep RL agent in simulation and deploy the learned policy onto an ESP32. That part worked.

And perhaps the most interesting part is that the same workflow can be applied to much more than a two-wheeled robot. With the right simulation, observations, reward function and hardware, there is plenty more to experiment with.

## References

<div class="project-references" markdown="1">

Baptista, J. (2024) ‘Actor-Critic Methods: SAC and PPO’, *Joel’s PhD Blog*, 24 January. Available at: [https://joel-baptista.github.io/phd-weekly-report/posts/ac/](https://joel-baptista.github.io/phd-weekly-report/posts/ac/) (Accessed: 17 December 2026).

Basari, A.A. and Zairi, A.S.N. (2026) ‘A Project-Based Design of a Two-Wheeled Self-Balancing Robot Using PID Controller’, *International Journal of Research and Innovation in Social Science*, 10(5), pp. 4617–4623. doi: 10.47772/IJRISS.2026.100500314. Available at: [https://rsisinternational.org/journals/ijriss/view/a-project-based-design-of-a-two-wheeled-self-balancing-robot-using-pid-controller](https://rsisinternational.org/journals/ijriss/view/a-project-based-design-of-a-two-wheeled-self-balancing-robot-using-pid-controller) (Accessed: 17 December 2026).

BenkhiraAhmedBaderEddine1 (n.d.) *Two-wheeled self-balanced robot built with Arduino* [GitHub repository]. Available at: [https://github.com/BenkhiraAhmedBaderEddine1/A-two-wheeled-self-balancing-robot-with-an-Arduino](https://github.com/BenkhiraAhmedBaderEddine1/A-two-wheeled-self-balancing-robot-with-an-Arduino) (Accessed: 17 December 2026).

Control Tutorials for MATLAB and Simulink (n.d.) *Inverted Pendulum: PID Controller Design*. University of Michigan. Available at: [https://ctms.engin.umich.edu/CTMS/index.php?example=InvertedPendulum&section=ControlPID](https://ctms.engin.umich.edu/CTMS/index.php?example=InvertedPendulum&section=ControlPID) (Accessed: 17 December 2026).

Drift Team (2026a) ‘MuJoCo: The Physics Engine Robotics Research Quietly Runs On’, *Drift*, 23 June. Available at: [https://www.godrift.ai/blogs/what-is-mujoco](https://www.godrift.ai/blogs/what-is-mujoco) (Accessed: 17 December 2026).

Drift Team (2026b) ‘PID vs. MPC vs. Reinforcement Learning: How Robots Control Movement’, *Drift*, 13 October. Available at: [https://www.godrift.ai/blogs/pid-vs-mpc-vs-reinforcement-learning](https://www.godrift.ai/blogs/pid-vs-mpc-vs-reinforcement-learning) (Accessed: 17 December 2026).

GeeksforGeeks (n.d.) *Soft Actor-Critic Reinforcement Learning algorithm*. Updated 26 June 2025. Available at: [https://www.geeksforgeeks.org/deep-learning/soft-actor-critic-reinforcement-learning-algorithm/](https://www.geeksforgeeks.org/deep-learning/soft-actor-critic-reinforcement-learning-algorithm/) (Accessed: 17 December 2026).

Guizzo, E. (2018) ‘Types of Robots’, *ROBOTS: Your Guide to the World of Robotics*. IEEE, 1 August. Updated 23 May 2023. Available at: [https://robotsguide.com/learn/types-of-robots](https://robotsguide.com/learn/types-of-robots) (Accessed: 17 December 2026).

Hymel, S. (2023) ‘How to Tune a PID Controller’, *Maker.io – Powered by DigiKey*, 18 September. Available at: [https://www.digikey.nl/en/maker/projects/how-to-tune-a-pid-controller/9ee9a111aef049af9f84f785779989ec](https://www.digikey.nl/en/maker/projects/how-to-tune-a-pid-controller/9ee9a111aef049af9f84f785779989ec) (Accessed: 17 December 2026).

Hymel, S. (n.d.) *Workshop: Reinforcement Learning for Robotics* [GitHub repository]. Available at: [https://github.com/ShawnHymel/workshop-reinforcement-learning-for-robotics](https://github.com/ShawnHymel/workshop-reinforcement-learning-for-robotics) (Accessed: 17 December 2026).

Inventec AI Center (2026) *Inventec to Showcase Next-Generation AI Infrastructure and Intelligent Solutions at COMPUTEX 2025*, 28 May. Available at: [https://ai.inventec.com/en/inventec-brings-ai-factory-to-life-at-computex-2026/](https://ai.inventec.com/en/inventec-brings-ai-factory-to-life-at-computex-2026/) (Accessed: 17 December 2026).

Inventec Corporation (2025) *Inventec to Showcase Next-Generation AI Infrastructure and Intelligent Solutions at COMPUTEX 2025*. Inventec AI Center, 23 May. Available at: [https://ai.inventec.com/en/news/inventec-to-showcase-next-generation-ai-infrastructure-and-intelligent-solutions-at-computex-2025/](https://ai.inventec.com/en/news/inventec-to-showcase-next-generation-ai-infrastructure-and-intelligent-solutions-at-computex-2025/) (Accessed: 17 December 2026).

Inventec Corporation (2026) *Inventec Showcases Next-Generation AI Infrastructure and Robotics Innovation at NVIDIA GTC 2026*, 10 March. Available at: [https://ebg.inventec.com/en/news/Press%20Release/2026/117](https://ebg.inventec.com/en/news/Press%20Release/2026/117) (Accessed: 17 December 2026).

Llamas, L. (n.d.) *PID Controller Simulator*. Luis Llamas. Available at: [https://www.luisllamas.es/en/pid-controller-simulator/](https://www.luisllamas.es/en/pid-controller-simulator/) (Accessed: 17 December 2026).

Lum, C. (2023) *Introduction to PID Control* [Video]. YouTube, 1 May. Available at: [https://www.youtube.com/watch?v=_VzHpLjKeZ8](https://www.youtube.com/watch?v=_VzHpLjKeZ8) (Accessed: 17 December 2026).

OpenAI (n.d.) *Part 2: Kinds of RL Algorithms*. Spinning Up in Deep RL. Available at: [https://spinningup.openai.com/en/latest/spinningup/rl_intro2.html](https://spinningup.openai.com/en/latest/spinningup/rl_intro2.html) (Accessed: 17 December 2026).

Shao, W. (2026) ‘Exclusive: OpenAI disbands its stand-alone robotics team as its general models start running robots’, *Fortune*, 13 November. Available at: [https://fortune.com/2026/11/13/openai-robotics-team-disbanded/](https://fortune.com/2026/11/13/openai-robotics-team-disbanded/) (Accessed: 17 December 2026).

</div>
