# Sprint 1 Report  
Prepared by: Ron Patrick, Mark Jannenga, Reese De Wind

## Intended Progress

It was our intention to create a working mock up of the artificial neural network and be able to at least read in the data from the [Kaggle.com](https://www.kaggle.com/c/data-science-bowl-2017) data mining competition by the first sprint.  We were taking the perspective that since we did not know how to create one already, it would be a learning experience and we would also assess the viability of an ANN for a device to process the data in the Lung Cancer Detection data mining competition.  

## Progress Reflection

We have made significant progress in the development of an ANN.  We first created a sequential version that solved basic problems with very few actual neurons and hidden layers.  For example, the first problem solved was teaching the computer to count to the next number higher in binary.  One in binary is 0b001, so the next number higher would be 0b010.  Training the neural net to do this can be done by hand, but it was necessary to get the equations we were using correct.  

The algorithms involved in back-propagation are not trivial ones.  It took a while to pull them all together to write our own code.  The first sequential version worked fine, however, the equations did not involve a gradient descent function.  The first type of ANN we coded used a “momentum” variable as opposed to a gradient descent function in order to get past local minima that exist in functions.  A gradient descent function allows us to move towards a global minimum, momentum does the same thing only with a different philosophy.  Once we got that working.  We worked towards optimizing the ANN to run in less time.  We managed to parallelize the program by using the Thrust library from nVidia and leveraging video hardware we each have on board our computers to run operations simultaneously on matrices of numbers.  

After we found that the Cuda version does actually give us a large speedup, it looks like we will be able to use this code as a viable device to process Kaggle data to make a respectable entry into the competition.  

We then ran the code on a more complex problem.  The MNIST data set for recognizing handwritten digits is well known as the “Hello, World” of machine learning.  We are currently able to make significant progress on this problem quickly.  This is encouraging.  We did not even use any image reducing our image processing algorithms, we simply plugged in each pixel of the 28x28 images as an input node to our neural network a told the computer to figure it out.  It works really great and it is fast.

## Problems Encountered

There were some technical difficulties encountered in managing the large data set from Kaggle. The data was compressed in a .7z format and encrypted with a password, which was provided on the Kaggle web page. For some reason, at the end of the hour long extraction process, 7zip on Linux would say the password was incorrect. Due to the length of time needed to attempt an extraction, it took quite a while to diagnose and fix the problem and successfully extract the data, which is 112.3 GB once uncompressed. The size of the data set led to additional problems for each group member to find enough space to store the data locally.  

Another problem was the knowledge gap between the group members regarding machine learning and artificial neural networks, in particular. This lead to certain group members taking on a disproportionate amount of work. Moving forward, we need to come up with better divisions of labor so that members of the group with less knowledge of machine learning can better contribute.  

Since we had not settled on a project idea until just before the feasibility report was due, a large part of this sprint involved experimentation and research. As such we did not have clear goals or milestones set on GitHub for this sprint, and really didn’t start tracking specific issues until quite late into the sprint. We now have a better idea of what we are going to do and how, which should allow us to better track issues in the next sprint.  

## Projected Progress

For the next sprint, we would like to be able to feed the Kaggle data into our ANN and have it actually produce a result in the form of a .csv file that can be submitted to the Kaggle leaderboards. To achieve this, we need to devise a way to preprocess the raw data into something usable by the ANN - just dumping a bunch of raw pixel data is not likely to produce accurate results, and would likely be prohibitively time consuming.  

## Conclusion

The overall status of the group and project is looking an order of magnitude better than it did during our feasibility report.  We had doubts.  Now we have less doubt about whether or not this project will work. Not only do we have a better outlook on the future of our project we have more ideas about where to go next with it.  Now that we have something that works, we can look into optimizing it and possibly further parallelizing it to run on multiple computers simultaneously.  This would reduce the amount of time to ‘try out’ different approaches to preprocessing the large amount of data necessary for the Kaggle competition.  