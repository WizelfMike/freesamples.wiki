# Machine Learning
Author: Mitchel Vonk,  
Created on: 27-02-2025,  
Last edited on: 27-02-2025,  
Last edited by: Mitchel Vonk  

## Introduction
For our game, we wanted the enemy to be controlled by AI. In the Unity game engine, there's two out of the box ways of doing this: ML-Agents package and the Behavior package.
We had decided for using the ML-Agents as it offered a great way of training and using machine learning models.

## Training
Training is a necessary step in  creating a model for our AI. Luckily, Unity has a nice tool for this using Python with PyTorch.
From the command-line, I can use the mlagents-learn to as such:
```bash
> mlagents-learn --run-id id
```
to start with training my ai with the given run-id.
At the end of the training, this will create a model that can then be imported into the engine.

https://github.com/user-attachments/assets/28d76bef-c8e0-4828-9e0a-e9b2d1e07dc5

Above an example of training a model to get to the ball (its goal)

## Engine Usage
![image](https://github.com/user-attachments/assets/68de9be1-edce-467c-890b-64a3e8c85e26)  
The above image is an example of how the ML-model is used in the engine. It's a combination of a "Behavior Parameters" component and an "Agent" component. The "Vector Observation > Space Size" describes the size of the input layer and the "Vector Observation > Stacked Vectors" describes how many previous inputs are used for determining its next action.
Under "Actions", we are only using 1 "Descrete Branch" that has 4 possible outcomes: 0, 1, 2 and 3 (upperlimit-exclusive). We use this value to decide its preference cardinal direction in which it will go at the next intersection.
  
The behavior component is used for configuring the ML-model and the agent passes info to the observation (input layer) and receives the action (output layer) given by the model.  
![rider64_cDLiuDU5Dg](https://github.com/user-attachments/assets/da1b1f6c-ad65-4741-a975-603ed7c153df)
![rider64_il2yMcohh5](https://github.com/user-attachments/assets/0f72188e-b074-4c51-8fa8-260c068163c4)

***
