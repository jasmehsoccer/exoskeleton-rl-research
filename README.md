# Personalized reinforcement learning for wearable robotics

This project explores how a lower-limb exoskeleton could adapt its hip and knee assistance to different gait patterns. The research combines gait-feature extraction, simulation, and a reinforcement-learning controller. See [the project overview in Jasmeh Singh's portfolio](https://jasmehrobotics.vercel.app/research/rl-wearable-robotics.html) for the motivation and scope.

## What this repository contains

This is a documentation-only project summary. It does not contain the research implementation, gait data, recordings, models, checkpoints, or manuscript. It is not a reproduction package or a hardware deployment guide. The checks below were run on the local development version; they cannot be rerun from this repository.

## Local verification

- Python syntax checks passed for 157 source files.
- The robotics math, decision-control, and stable-tracking validation scripts passed.
- In the analytic simulator, a seeded reset and 100 zero-action steps completed with finite observations and rewards. The analytic configuration returned a 56-value observation and accepted four action values.

These checks establish basic software operation and consistency for the tested components. They do not establish training reproducibility, performance in Isaac Lab, a benefit to users, or physical safety.
