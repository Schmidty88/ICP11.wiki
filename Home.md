In this wiki I will be explaining what I did to the code and the outputs that I was given.

The standared output for simple.py looks like 
![](https://github.com/Schmidty88/ICP11/blob/master/Source/DeepLearning_Lesson4/DeepLearning_Lesson4/simple_ae.png)

After getting the graphs from tensorBoard we get some thing that looks like a nice exponential decline.
![](https://github.com/Schmidty88/ICP11/blob/master/Documentation/ICP11/tensorboardscalarICP11.PNG)

Following through with the other instructions I then changed the optimizer to 0.5 and got a slightly different output
![](https://github.com/Schmidty88/ICP11/blob/master/Source/DeepLearning_Lesson4/DeepLearning_Lesson4/simple_ae1.png)

Then putting the parameters back to normal I changed the steps to 15,000 and got a graph that looked different but only on the bottom half of it.
![](https://github.com/Schmidty88/ICP11/blob/master/Source/DeepLearning_Lesson4/DeepLearning_Lesson4/simple_ae2.png)

Moving toward the stacked_ae.py file I got a standard graph that would look like. 
![](https://github.com/Schmidty88/ICP11/blob/master/Documentation/ICP11/part1_stacked.png)

With a tensorBoard graph of--
![](https://github.com/Schmidty88/ICP11/blob/master/Documentation/ICP11/TensorBoardpt1_stacked.png)

Going through and making the first to the learning rate the graph changed the ordering to.
![](https://github.com/Schmidty88/ICP11/blob/master/Documentation/ICP11/part1_learningRate_0.5.png)

The second part of the task was to change the optimizer. I decided to go with 1.0 on this and it gave me an output of.
![](https://github.com/Schmidty88/ICP11/blob/master/Documentation/ICP11/part1_stacked_optimizer%401.0.png)

The last part of this was to change the step size. Since it took so long to compile the first time I dropped the steps to 5000. Which did change my output and I got. 
![](https://github.com/Schmidty88/ICP11/blob/master/Documentation/ICP11/part1_stacked_step5000.png)



