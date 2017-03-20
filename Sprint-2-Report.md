# Sprint 2 Report  
Prepared by: Ron Patrick, Mark Jannenga, Reese De Wind  

## Intended Progress  

For the this sprint, we were thinking we would be able to feed the Kaggle data into our ANN(Artificial Neural Network) and have it actually produce a result in the form of a .csv file that can be submitted to the Kaggle leaderboards. To achieve this, we needed to devise a way to preprocess the raw data into something useable by the ANN - just dumping a bunch of raw pixel data is not likely to produce accurate results, and would likely be prohibitively time consuming.  We are currently right up to the point where we have data ready to try on the ANN but haven’t had enough of it for a trial run.  

## Progress Reflection  

A decent chunk of this sprint dealt with converting data from one format to another through preprocessing. Although this came with several issues along the way, the majority of the goals we set out were achieved. As of now data can be correctly pre-processed and formatted in such a way that the neural network can use it. Because of computational power at our disposal and limits on the resources we can use, the neural network and the preprocessed data have yet to fully merge, but the pieces are in place on both. As soon as the bridge between the two is constructed both sides will be able to meet in the middle. Due to the fact that the neural network is implemented in c++ and the the preprocessing is all done in python some method needed to be created to pass the data from one to other. Overall a good amount of progress was made on both sides to work together, as soon as all the data is fully pre-processed we will be able to uncover exactly we are in terms of success.  

## Problems Encountered  

The sheer size of the data set and the computational complexity of preprocessing it complicated things during this sprint. Once we had a preprocessing algorithm completed, it took about 3 minutes to process a single patient. With more than 1500 patients in the data set, it would take a single core on a single machine more than 3 days to process. To get around this problem, we started working on massively parallelizing the preprocessing on all the lab computers in the EOS, Arch, and Datacomm labs. This lead to further problems as we quickly ran into the user quota on the lab computers. As of right now, we have a bash script capable of swapping data between an external hard drive and the lab computers, but it is an imperfect solution. We intend to look into getting some space set aside on the network for the next sprint.  

## Projected Progress  

We need to make at least one competition submission and have our model submitted by April 7 in order for us to continue on to stage 2.  We think this is doable within the next sprint time period.  We are going to look into porting the pre-processing code into C++ in order to speed things up.  Also that would make it easier to combine the two programs into one.  We still would need to iterate over every single patient, however, before starting the training.  We can investigate using ‘compiled’ Python so that we can leverage the massively parallel processing of a GPU for pre-processing as well.    

## Conclusion

The pre-processing has some issues in regards to speed, and we’re somewhat limited in terms of hardware to run over all the data in a reasonable amount of time. That being said we’ve got some ideas on how to solve these issues, and we may even end up moving the data into a faster language. In terms of challenges that’s the only barricade we find ourselves up against, if we can push past it the final sprints look favorable. Ultimately we were able to meet the goals for the sprint and understand what there is still to do. Unlike early sprints we have direction, goals, and a grip on what needs to be done in order to achieve those goals.  