# Detecting Lung Cancer with a Parallel Artificial Neural Network  

### Capstone Project 
Ron Patrick
Mark Jannenga
Reese De Wind

## Abstract  

This project centered around a Kaggle.com data-mining/machine-learning competition.  The goal was to help improve early lung cancer detection in high-risk patients using machine learning and image processing of CT scans.  Teams were only allowed to use open source software.  We constructed an artificial neural network from scratch to assist in making predictions and parallelized the code several different ways as the data set is very large and computationally intensive.  The final version runs on a scalable cluster of computers using OpenMPI and other parallel open source libraries.

## Introduction  

Early detection of lung cancer gives patients a better chance of fighting it.  Lung cancer effects 225,000 people every year in the United States and costs the health care system $12 billion.  In December 2016, Congress passed the 21st Century Cures Act authorizing $1.8 billion in funding for the Cancer Moonshot over the next 7 years.  The Cancer Moonshot program was designed to accelerate cancer research and make more therapies available to more patients, while also improving our ability to prevent cancer and detect it at an early stage.

The goal of the Kaggle competition was to offer incentives to help accelerate research into machine learning and data mining algorithms focused on early detection of lung cancer.  This capstone project did just that.  

Having no prior experience creating or using machine learning algorithms, we created an artificial neural network from scratch and a system of image preprocessing to help deal with the large amounts of raw information the Kaggle competition demanded we process.  Our system works well and as it was intended to work.  It’s quite fast as well.  Several version were developed during this project all of which were parallelized.  A version using the massive parallel processing power of GPUs was first considered, developed successfully, and rejected due to the requirement of having to load many large image files into video memory repeatedly.  A version using OpenMPI message passing, experimental GNU parallel array transforms, and accelerated parallel linear algebra libraries was finally used as it allow the program to leverage multiple computers and multiple CPU cores within a computer simultaneously to work one giant problem.  

## Preprocessing  

The initial raw data provided by Kaggle was formatted as folders of individual DICOM images associated with a given patient. Although the file format and directory structure were standardized, the images themselves were not. Some patients had more CT scans than others, and some scans had a higher resolution than others. Artificial intelligence and machine learning algorithms are highly dependent on having a standardized input, so we needed to standardize the data.

Fortunately, DICOM images have metadata embedded in them specifying the X, Y, and Z coordinates of a scan, as well as the thickness represented by each scan. Using this data, we were able to assemble 3d models of each patient’s lungs and resample the models to a standard size. 

Other steps were also taken during preprocessing to remove some of the unneeded data. The “color” of every pixel in a CT scan corresponds to a certain density of material. CT scans are calibrated to measure density in terms of Hounsfield Units, but the pixel data of the images wasn’t in those units, so we needed to do some conversion. Once that was done, we could filter out different parts of the images. For example, we could remove all the air pockets and bone from the image and be left with only soft tissue.

## Artificial Neural Network  

The artificial neural network (ANN) designed for this project was developed first as a proof of concept to process a small test and training set commonly used by machine learning programmers to run image recognition of handwritten numbers.  The National Institute of Standards and Technology offers a modified dataset of handwritten numbers (MNIST dataset).  We use the word “small” to describe the dataset, however the only thing small about the dataset were the images themselves.  The ‘modified’ dataset contains 70,000 small images (60,000 for training and 10,000 for generalization testing of the ANN).  Each image is 28x28 pixels.  Our GPU accelerated proof of concept can process, learn, and generalize this dataset very quickly.  It takes less time for our proof of concept version to become around 90% accurate with this dataset than it does to make a pot of coffee.   Considering how fast that was and the fact that absolutely no preprocessing was done on the MNIST images made the ANN created seem like a useable algorithm for the larger Kaggle dataset.

In contrast to the MNIST dataset, the Kaggle dataset consists for around 1600 patient folders each with approximately 200-300 images.  Each of those images are (scaled properly) 512x512.  We knew ahead of time that naively plugging in the raw pixels from the Kaggle dataset was not going to work well.  Here’s why.  At full resolution, each patient would have 490 slices of CT scans along their abdomen. Each slices is 490x490 pixels in size.  Even when converting each image to 8-bit grayscale and storing each pixel as one byte in a file and in memory, each patient's file would be of the size 490x490x490 bytes which is 112.2Mb.  Running 1595 of those 122Mb files through the ANN repeatedly while training is obviously untenable.  Especially when considering each layer of the ANN needs an order of magnitude of memory to store connection weights and biases for the hidden layers of the ANN.  Naturally we’re going to need some kind of image preprocessing.

At the risk of over-generalizing, the ANN is basically a giant Markov Chain or an endless series of change matrices.  When the back-propagation phase begins during the training of each patient file, partial derivatives are used to better calculate how fast the weights and biases should change and also to help keep the neural network from falling into a ‘valley’ of conflicting neurons’ learning curves.  The program allows for dynamic resizing of the neural network at the command-line so as to experiment with varying numbers of hidden layers, varying number of neurons in each hidden layer, as well as dealing with constant size changes of each preprocessed input file as our preprocessing code starts to evolve.  The number of computers in the cluster of computers used is also scalable.

Each computer in the cluster processes it’s separate portion of the entire dataset and stores how it thinks the weights and biases for the overall neural network should be changed.  After each epoch (one epoch is when all training files in the set have been processed once), each computer in the cluster sends to each other computer in the cluster what their weights and biases change matrices looks like.  Then each computer changes it’s own weights and biases according to the whole network and begins again with another epoch.

The program shows it is possible to train an ANN to learn the entire training set with a simple 163,000 x 7 x 1 neural network.  However, such a small network will not generalize well and doesn’t make accurate predictions on patients files it has never seen before.  Also the selected amount of 163,000 input pixels is a very, very small proportion of the actual size of each patient’s 3D model of their lungs.  Many different variations of input image sizes and hidden layers numbers and sizes were experimented with.  Some of which took half an hour to process one epoch.  Each of those were given enough time to succeed and process, but once the ANN begins, it’s nearly impossible to do anything else with the computer cores consumed by the artificial neural network.  You can see how running an experiment and seeing if it will bear fruit takes a lot of time.  The cluster of ten computers that our sponsor Microsoft provided worked well, but we could have used a lot more computers than that.    

## Parallelization

The sheer size of the data set and computation complexity of the algorithms used led to problems with extremely long processing times. The stage 1 data, for example, consisted of more than 286,000 images from 1,596 patients, for a total of more than 140 GB. Our first preprocessing algorithm took approximately 3 minutes in order to complete the preprocessing of a single patient. Executing this algorithm sequentially on a single core would have taken approximately 3 days to complete. Even with multi-threading, this was a prohibitively long run time.

In order to cut down the time needed to complete the preprocessing, we split up the work amongst multiple computers. This was done by creating a bash script that distributed the work across every available computer in the EOS, Arch, and Datacomm labs. It first checked if there were any other users on the machine, and if not, started a thread to preprocess a single patient. It kept the thread count on each machine under a certain limit and continuously checked for new users logging in before starting new threads, so as to not monopolize any machine for too long. In order to accommodate the storage needs for both the raw data and the preprocessed output files, we gained access to the faculty research drive on the EOS network.

Although using EOS was able to get the preprocessing time down to under 30 minutes, it was still prone to errors and vulnerable to fluctuating network usage. We eventually gained access to a cluster of ten machines on Microsoft’s Azure cloud platform from our corporate sponsor. Although slightly slower than the EOS cluster, Azure was more stable since we were the only ones using those particular machines, and we eventually reworked the preprocessing to run on it instead.

## Ethics and Professional Practice

In our initial prospectus document, we were unsure as to what, exactly, our project was going to be, although we had decided to do something with artificial intelligence. Due to this uncertainty, we chose to focus on principles that we thought might broadly apply to artificial intelligence. Many of these principles did come into play.  

#### 3.14. Maintain the integrity of data, being sensitive to outdated or flawed occurrences.  

One of the biggest challenges in the field of artificial intelligence is gathering the extremely large data sets required for the purposes of training a model. Flawed data and outliers are bound to arise. Fortunately, the data set that we used for this project was already assembled for us by Kaggle, and was free of any significant problems. Some flaws were introduced when we ran preprocessing -- for example sometimes the tray or bed the patient was lying on showed up in our 3d models -- but we did our best to locate these edge cases and correct for them.

#### 1.03. Approve software only if they have a well-founded belief that it is safe, meets specifications, passes appropriate tests, and does not diminish quality of life, diminish privacy or harm the environment. The ultimate effect of the work should be to the public good.  

The ultimate effect of this work did most certainly serve the public good. Lung cancer strikes an estimated 225,000 people annually in the United States, accounting for approximately $12 billion in health care costs. The Kaggle competition was conceived as part of Vice President Joe Biden’s “Cancer Moonshot” initiative, the aim of which is to achieve 10 years of progress in cancer diagnosis, prevention, and treatment in half that time. While our work certainly didn’t cure cancer or eliminate the need for radiologists, it was a step in the right direction.

#### 8.04. Improve their understanding of the software and related documents on which they work and of the environment in which they will be used.  

At the beginning of this project, most members of the group knew nothing or almost nothing about artificial intelligence. We learned a great deal about the topic, specifically about artificial neural networks, in the process of working on this project. As work progressed, we found ourselves learning more about parallelization on multiple machines through a variety of methods, from simple SSH scripts to the OpenMPI library.

#### 5.04. Assign work only after taking into account appropriate contributions of education and experience tempered with a desire to further that education and experience.  

Due to the relative lack of experience of several of the group members in the field of artificial intelligence, appropriate divisions of labor were not immediately apparent in the early stages of this project. This led to an imbalance of the work load. Each member of the group did eventually find an area in which they could contribute, but we could have done a better job with this.

#### 3.13. Be careful to use only accurate data derived by ethical and lawful means, and use it only in ways properly authorized.  

The majority of the work done was based on existing material and knowledge that can be easily found, but most of it was done from scratch or through following open tutorials. All other data was supplied via Kaggle and authorization of sensitive material such as CT scans were given for any data used through Kaggle itself.

#### 7.04. Review the work of others in an objective, candid, and properly-documented way.  

Each sprint the work of others was discussed among teammates and through the documents provided through the course itself. This allowed each member to document each other’s contributions in a structured and candid manner.

#### 6.06. Obey all laws governing their work, unless, in exceptional circumstances, such compliance is inconsistent with the public interest.  

All laws were followed, no sensitive information was received without authorization nor was any information spread or disclosed in any form. There weren’t many laws that applied to our work and it was quite easy to meet all governing laws on the subject matter.

#### 3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose.  

The goals and objectives of our venture were indeed achievable, although broad and somewhat vague. The goal was to enter and compete in the Kaggle competition for lung cancer detection, although no specific goals as to how well we placed were given initially. The overarching concepts were achieved by the end of the project however, and a neural network and supporting software were developed and deployed.


## Teamwork Reflection  
    
Our teamwork had several ups and downs throughout the course of the project. Although things didn’t go perfectly, everyone came together for presentations, slides, the PCEC event, and documentation. Communication was a strong point after the first couple weeks and never ended up being much of an issue. The project gave interesting insight to working collaboratively with little physical contact between members, as none of us live on campus and have widely varying schedules and timing between classes inhibiting physical meetups. Slack ended up being a strong medium for communication between members and fit the needs of the group well. Google docs as well as other online mediums were leveraged for simultaneous work which made things, such as this report, considerably easier to work on.

## Conclusions  

The project ultimately met the goals laid out in the beginning of the semester, fairing well in the Kaggle competition and introducing new technologies and knowledge. It was difficult due to lack of knowledge to determine the hurdles that would be faced, or to lay them out in a structured manner. This was reflected in the use of ZenHub as most stories were added retroactively. With the exception of that hiccup the project ended up being an interesting challenge that revealed itself along the way. The Kaggle competition set up good long term goals and introduced new challenges. In terms of challenges we had to deal with new data formats, the filtering and reconstruction of data, as well as memory and time constraints. To overcome these we preprocessed information, built a neural network, and parallelized it for speed. In hindsight there were improvements that could have been made, but given the knowledge and limitations at the time the endeavor went well. Some of the goals of this course were to work in collaborative environments, test new technologies, and introduce us to real projects. In that context the project was a success.
