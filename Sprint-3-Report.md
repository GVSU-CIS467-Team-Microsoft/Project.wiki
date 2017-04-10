# Sprint 3 Report
Prepared by: Ron Patrick, Mark Jannenga, Reese De Wind

## Intended Progress  
    
For this sprint, we needed to get the data stored somewhere centralized so that it could be preprocessed more quickly and the entire group could have access to it. We were considered approaching Lawrence to gain access to additional storage on the lab computers, and we also considered talking with Eric to gain access to Microsoft Azure. Once the data was somewhere centralized and preprocessed, we needed to feed the training into the Artificial Neural Network (ANN) and have it produce predictions on the unlabeled data in a csv format for submission to Kaggle. We had a deadline of April 7 to submit our model and answers. Following the completion of these requirements, we intended to try to optimize both preprocessing and the ANN to increase accuracy and decrease runtime.

## Progress Reflection  

We were able to get access to the research data space on EOS for the purposes of storing our data, and we were also able to gain access to Azure from Eric. Once we were set up on Azure, we uploaded all of the data there and were able to use a cluster of 10 machines, each with 27.5 Gb of RAM and 4 Xeon cores. Once everything was uploaded, preprocessing went smoothly and we were able to successfully feed the data into the ANN and have it produce csv formatted output.  Our first submission scored a log loss of 0.61264, placing us in 888th place on the leaderboard. Overall we completed the goals we set for sprint 3, but there is still a lot of room for improvement.

## Problems Encountered  

The shear size of the data makes it difficult to run any kind of trial-and-error type of experiments.  Trying a new theory about preprocessing the data with the Python script means either running the script in parallel on 50 EOS machines or 10 machines on Azure.  Also there’s a mysterious issue that prevented some of the parallel python script runs from completing without an error code of any kind.  

Due to time constraints many of the larger overhauls that could potentially increase efficiency or accuracy of predictions would be difficult to implement before the submission due date for part two.  

The shear size of the data also makes it difficult to try different settings with the ANN.  Trying various learning rates and different layer configurations takes time because we need to see if the ANN is over-training or not and to see that we need to have it run for a while.  And once that’s running, it’s difficult to do anything else with the computers consumed by the ANN.  

We needed to slightly refactor the C++ code to preprocess stage 2 data due to disk limitations on the cloud. We also had to delete some of the stage 1 data on EOS to make room for stage 2 data.  It’s unclear if there is a strict space limitation on the research area, but it was difficult to keep our area within the 300Gb cap we had originally asked for.  

We needed more time to experiment with new ways of preprocessing the data.  For example, lossless image compression seems like something to look into.  It would both decrease the number of inputs to the ANN and save disk space.  Also no information is lost in compression, so since the ANN doesn’t distinguish between pixels and compression statistics, it would probably work just as well.  The ANN would run faster and we could generalize the larger problem more quickly and make better decisions on how to proceed from there.  

Also I would have to nice to have a few more machines to work with.  EOS is constantly busy and the network does not behave in a consistent predictable manner.  

## Projected Progress  

The final submission deadline for the competition is April 12th, and our final model had to be submitted on April 7th. The changes we can make at this point are minimal aside from adjusting parameters within the model and allowing the ANN more time to train. The final sprint will be focused on preparing presentation materials for the PCEC project day, demo video, and final report. Since this project is largely based on number crunching and long processing times going on behind the scenes, we will need to get creative for a demonstration.  

## Conclusion  

Overall the goals, which were primarily to increase accuracy of prediction and simply to get everything set up in an environment in which it could be run were met. Coming into this sprint the primary tasks were already completed, and improvement and hardware were the only major tasks left to complete. Other than incremental improvement and tweaking, some formatting had to be done on the output of the data to ensure it was in an acceptable csv format for the competition as well. There were some small hurdles moving data into EOS and azure, and both memory and hardware space became limitations, but overall they were a large improvement to running it locally. Going into future sprints we will be able to focus on projects demos and reports, with the possibility of tweaking and improving the neural network to some degree as well.