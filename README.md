<h1 align="center">WellPath</h1>

<p align="center">
<strong>Job Search Wellness Assistant</strong><br>
Human-Robot Interaction Course Project | Uppsala University | 2025
</p>

<p align="center">
<img src="https://img.shields.io/badge/Language-Python-blue"/>
<img src="https://img.shields.io/badge/Robot-Furhat-orange"/>
<img src="https://img.shields.io/badge/Research-HRI-green"/>
<img src="https://img.shields.io/badge/Interaction-Empathetic-purple"/>
</p>

## Overview

WellPath is a Furhat-based social robot designed to explore emotional support and career guidance for university students during the job search process.

This project investigates how different robot communication styles influence users' emotional responses and interaction experiences, with a particular focus on empathetic and neutral conversational strategies.

## Research Questions

- How do empathetic and neutral robot communication styles influence user experience?
- How does robot communication style affect perceived helpfulness, stress, confidence, satisfaction, and engagement?
- What interaction design considerations are important for emotionally supportive social robots?

## User-Centered Design

The application was developed through a user-centered research process involving:

- Questionnaire survey with 33 participants
- Semi-structured interviews with 4 participants
- Development of three user personas using K-means clustering
- Dialogue and interaction design informed by user needs

## Interaction Strategies

| Interaction Style | Characteristics |
|---|---|
| Empathetic | Emotional acknowledgment, encouragement, validation, and supportive communication |
| Neutral | Objective guidance, structured information, and practical career strategies |

## System Architecture

<p align="center">
  <img src="dialogue-workflow.png" width="400" alt="WellPath Dialogue Workflow"/>
</p>

<p align="center">
  <em>WellPath dialogue workflow supporting emotion-aware responses and multi-turn conversational interaction.</em>
</p>

The system integrates the following components:

- Text-based emotion recognition
- Dialogue management
- Style-specific response libraries
- Context-sensitive response generation
- Multi-turn conversational interaction
- Furhat-based speech and facial expressions

## Repository Structure

| File / Directory | Description |
|---|---|
| `main.py` | Application entry point |
| `dialogue_manager.py` | Dialogue management |
| `emotion_recognition.py` | Emotion recognition |
| `user_data.py` | User data management |
| `config.py` | System configuration |
| `modules/` | Supporting functional modules |

## User Study

A between-subjects experiment was conducted to investigate the effects of different robot communication styles.

| Study Component | Description |
|---|---|
| Participants | 16 |
| Experimental Design | Between-subjects |
| Empathetic Condition | 8 participants |
| Neutral Condition | 8 participants |
| Interaction Duration | Approximately 10 minutes |
| Evaluation | Pre- and post-interaction questionnaires |
| Statistical Methods | Independent samples t-test, Mann-Whitney U test, Cohen's d |

The experimental procedure consisted of three stages:

1. Pre-interaction questionnaire
2. Interaction with the Furhat robot
3. Post-interaction questionnaire and qualitative feedback

## Experimental Results

| Measure | Empathetic | Neutral | Cohen's d | p-value |
|---|---:|---:|---:|---:|
| Stress | 2.83 | 3.11 | -0.35 | .499 |
| Confidence | 3.58 | 3.77 | -0.27 | .915 |
| Satisfaction | **4.05** | 3.33 | **0.98** | .069 |
| Helpfulness | 3.81 | 3.60 | 0.40 | .387 |
| Engagement | 2.79 | 2.94 | -0.43 | .399 |

<p align="center">
  <img src="sample-size-analysis.png" width="600" alt="Sample Size Analysis"/>
</p>

<p align="center">
  <em>Exploratory analysis of predicted p-values across different sample sizes.</em>
</p>

## Key Findings

- Empathetic interaction resulted in higher average user satisfaction, with a large effect size (Cohen's d = 0.98).
- None of the between-group differences reached statistical significance.
- Response latency and keyword recognition errors affected the overall interaction experience.
- Larger sample sizes and longer interaction periods are needed to further investigate the potential benefits of empathetic robot communication.

## My Contributions

My primary responsibilities focused on program design and implementation in collaboration with another team member.

- Conversational dialogue design
- Robot interaction and behavior implementation
- Collaborative experimental workflow design
- Development of experimental materials
- Collaborative execution of the user study

## Technologies and Methods

<p align="left">
<img src="https://skillicons.dev/icons?i=python,sklearn" />
</p>

Furhat Robotics · Emotion Recognition · Dialogue Management · K-means Clustering · User-Centered Design · Experimental Design · Statistical Analysis

## Limitations and Future Work

- Limited experimental sample size
- Short interaction duration
- Response latency and keyword recognition limitations
- Need for more context-sensitive dialogue generation
- Further evaluation in longitudinal and naturalistic settings

## Project Information

- University: Uppsala University
- Course: Human-Robot Interaction
- Year: 2025
- Team Members: Mu Tang, Shuxin Chen, Youya Zhang, Zixuan He

## Original Repository

This project was collaboratively developed as a university course project.

[Original Team Repository](https://github.com/YouyaZhang/Wellpath_robot)

## Disclaimer

WellPath is an educational research prototype. It is not clinically validated and is not intended to replace professional psychological counseling or mental health services.
