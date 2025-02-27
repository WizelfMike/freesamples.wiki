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

# Navigation
Author: Mitchel Vonk,  
Created on: 26-02-2025,  
Last edited on: 26-02-2025,  
Last edited by: Mitchel Vonk  

## Introduction
For our game, we want to be able to navigate through the playing-field. This playing field is primarily made up of: corners, T-junctions and intersections. Going from intersection to intersection is done by going on a straight path. So we don’t want to go through walls:  
![Unity_S3kC2jx77x](https://github.com/user-attachments/assets/8832cf6a-f5b7-4aab-81b0-15e52e8e8671)  

## Possible Solution
A possible solution could be placing nodes at each intersection that hold the data of allowed directions at the intersection:  
![image](https://github.com/user-attachments/assets/acfe6a21-5f71-4550-a224-a8f3f1a3c6ca)  
This node could be accompanied by a traverser which abides the rules of the intersection. That creates a system where the traverser depends on the intersection-node.

## Requirements
The traverser obviously needs a way to communicate with the intersection-node. This is done by asking the intersection-node the best-corresponding direction with the passed preference direction. The correspondence-value is also returned to the traverser so they can decide if the returned direction is to its liking. By having all this information, the traverser can properly navigate through: corners, T-junctions and intersections:
![image3](https://github.com/user-attachments/assets/4c1acba1-58a9-4995-b017-0b841e82a45c)

## Visual Sheet
![IntersectionNavigation](https://github.com/user-attachments/assets/9e9e9115-eeb5-4c0e-affe-276d04830218)

***