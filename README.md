# RL-projectII
Reinforcement Learning-Based Intelligent Traffic Signal Optimization for Smart Cities
The project implements and compares two model-free Reinforcement Learning algorithms: Q-Learning and SARSA. A simulated two-direction road intersection is developed to represent traffic flow, vehicle arrivals, waiting queues, and traffic signal phases. The RL agent observes the traffic conditions, selects an appropriate signal action, and receives rewards based on queue reduction and the number of vehicles served.

Q-Learning learns the optimal action using the maximum estimated future reward, whereas SARSA learns using the value of the next action actually selected by its policy. Both algorithms are trained under comparable simulation conditions.

Their performance is evaluated using average cumulative reward, average queue length, and total vehicle throughput. Graphical comparisons are generated to analyze learning performance and traffic management efficiency.

The main objective is to identify which Reinforcement Learning algorithm provides better adaptive traffic signal control under the simulated conditions. This approach can contribute to the development of intelligent transportation systems and sustainable smart-city mobility.
