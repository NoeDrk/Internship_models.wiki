# Introduction
This repo is dedicated to my internship in the Verguts Lab at Ugent

# Main aim
To better understand, how prediction error (PE) impact model (and human) learning, and how we can optimize learning using different learning strategies.

# Findings thus far

We've tackled this problem using different learning strategies aiming for differing levels of PE. The model had to learn multi-hot encoded word pairs, we divided the inputs and outputs into different sets of data which I will refer to as subsets. The subset to train on was chosen based on one of four strategy listed below. 

1. Max(PE), always chooses the subset with the highest prediction error
2. Min(PE), always chooses the subset with the lowest prediction error
3. Average(PE), always chooses the subset the closest to the average prediction error

The PE for each subset was calculated to be the mean(abs(Targets - predictions))

Theoretically we assume that the Max(PE) will be best for simple models/tasks because the loss function will be quadratic, but as the complexity of the model/task increases we expect the Average(PE) strategy to become the best, because we would focus on data we can learn from the most efficiently, avoiding exceedingly hard examples.

<img width="354" alt="image" src="https://github.com/NoeDrk/Internship_models/assets/130477810/e7a0c683-8406-41f1-b5f9-5465d8f837a4">


We found that the best strategy changes with the difficulty of the task.

* When the task is easy:
1. The maximum strategy learns the word pairs the fastest.
2. The minimum strategy doesn't achieve anything because the model rests on laurels.
3. And average strategy learns quickly but ends up plateauing see graph below

<img width="437" alt="image" src="https://github.com/NoeDrk/Internship_models/assets/130477810/1ff8bc38-b3d1-4eba-80ed-5ac2bc1f801a">

* When the task is hard:
1. The maximum strategy struggles to learn the word pairs potentially because of catastrophic interference.
2. The minimum strategy STILL doesn't achieve anything because the model rests on laurels.
3. And average strategy learns the fastest and the most but again, it ends up plateauing.

The subset chosen by the model is colored blue
![PE_barplots_avg](https://github.com/NoeDrk/Internship_models/assets/130477810/9780a529-faa6-45c5-b92d-ef3d88d4d0a4)

As training progresses, we can see that subset 1 is never chosen, because the average is dragged down by the two subsets that the models trains on, meaning that the model will never choose the other subset.

Until now we've had to assumed that the more complexe model/task will lead to a more complex error function.

We thus decided to test the different strategies directly on functions, using gradient descent to find the global minimum given a random start point.

Simple noise function

<img width="467" alt="image" src="https://github.com/NoeDrk/Internship_models/assets/130477810/d34cdfe9-67e2-4833-aadb-39a994a27e7b">

We found that when optimizing the simple quadratic noise function, the Max(Loss) strategy was the fastest, while the Average(Loss) ended up only minimizing half the function, ignoring the upper part.

<img width="618" alt="image" src="https://github.com/NoeDrk/Internship_models/assets/130477810/fb4de00c-42f0-4cb0-b6c9-55b3a328078b">

Complexe noise function

<img width="462" alt="image" src="https://github.com/NoeDrk/Internship_models/assets/130477810/5c527c8b-e7ac-47c1-aff5-17d1d563a17b">

We found that when optimizing the complexe noise function, the Average(Loss) strategy minimized what could be minimized the fastest, while the Max(Loss) got stuck trying to minimize the noisy part of the function.

<img width="818" alt="image" src="https://github.com/NoeDrk/Internship_models/assets/130477810/ddd9b412-2d0e-4f1e-805a-7a11eed658f2">



# Current questions

