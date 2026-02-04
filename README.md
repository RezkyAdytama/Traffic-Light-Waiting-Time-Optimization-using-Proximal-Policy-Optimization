## Traffic Light Waiting Time Optimization using Proximal Policy Optimization

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.x-yellow" />
  <img src="https://img.shields.io/badge/Reinforcement-Learning-blue" />
  <img src="https://img.shields.io/badge/PPO-Proxima%20Policy%20Optimization-green" />
</p>

Traffic congestion at intersections is a common problem in urban areas, often caused by inefficient traffic light control systems. Conventional traffic lights typically operate using fixed-time intervals, which do not adapt to real-time traffic conditions. As a result, vehicles may experience unnecessary waiting times even when traffic flow is low.

### Table of Contents
- [Dataset](#dataset)
- [Method](#method)
- [Results](#results)

### Dataset

The dataset used in this project is obtained by counting the number of vehicles in real time at traffic intersections.

Key characteristics of the dataset:
- Vehicle count per lane
- Traffic flow observed at each time step
- Data collected continuously to represent dynamic traffic conditions

### Method
This project applies Reinforcement Learning using the Proximal Policy Optimization (PPO) algorithm.

<img src="./img/line.png" alt="Line" width="100%">

### Results

<img src="./img/2.png" alt="Line" width="100%">