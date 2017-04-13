## Running Total: 66 Hours 40 Minutes
# Pre-Sprint

## 1/11/2017: 
Sent an email to mark detailing my class and work schedule so that we could determine a decent time to talk to Eric via Skype.

## 1/12/2017: 
Acquired the book 'Lean Startup' and began the first few chapters. 

## 1/13/2017: 
Discussed new times for Skype call with Eric, scheduled for Monday at 4pm.

## 1/16/2017:
Eric requested that the team answer the following questions, replied to email with my answers to them:
- When do you graduate?
- What is your post graduation plan?
- What excites you about computer science\information technology?
- What do you hope to gain from this class during the semester?
- Are there any technologies that you are familiar with and would like to use?
- Are there any technologies you'd like to try to learn this semester?

#### 1:00pm - 2:00pm:
Read the 90 page zenhub book

#### 3:00pm - 4:00pm
Set up Skype for business for upcoming Skype call

#### 4:00pm - 5:00pm
Engaged in skype chat with Eric Maino and other group members about our project, floated ideas around for possible problems to tackle, and discussed what common problems and hurdles arise when trying to do a deep learning project. 


## 1/18/2017:
#### 8:00pm - 9:30pm
Added information to prospectus and discussed some of the possible data sets that a neural network could work on, such as yeast genomes, music, or sign langauge.

## 1/29/2017:

#### 1:00pm - 2:00pm
Studied linear regression and the minimum squared error.

#### 2:00pm - 3:00pm
Learned about the math behind gradient descent for linear regression algorithms.

#### 4:00pm - 4:30pm
Reviewed the python language, in case we end up using it. Python seems quite similar to ruby with differing syntax.

## 1/30/2017
#### 8:00pm - 11:00pm
Talked with group and worked on slides for the feasibility presentation

## 2/1/2017
#### 8:00pm - 8:20pm
installed Imebra, downloaded all the necessary files, built with cmake and ant, made sure libraries linked correctly with g++;

#### 8:20pm - 10:30pm:
Created a small working example of pulling header and image data off a Dicom file

## 2/9/2017
#### 9:00am - 11:00am
Read through mark's neural network to try and get an understanding of how everything worked

## 2/12/2017
#### 8:00pm - 9:30pm
Continued reading the lean start up book

## 2/14/2017
#### 7:30am - 10:0am
Refreshed on gradient descent and implemented a simple gradient descent algorithm on two dimensional data

## 2/20/2017
#### 6:00pm - 7:00pm
Review methods of turning pixelized data into a feature vector, started reading the data bowl tutorial.

# 2/22/2017
#### 10:00am - 11:30am
worked on presentation for the next day

# 2/26/2017
#### 11:00am - 1:30pm
Followed a preprocessing tutorial over visual information, got the sample data set extracted locally, and installed necessary libraries including python3/pip3. Successfully extracted DICOM file information into 3d visualization of different tissues.
#### 1:30pm - 3:00pm
looked up different object serializers such as json and hdf5 to see if it would be easy to use a library to write array data to file in python and read back. Nothing seemed very useful

# 2/28/2017
#### 10:00am - 1:10pm
created a method in python to loop over every patients data and write the preprocessed information into a file with a custom structure. Created another python function to read it back in for testing, and then created a c++ function based off of it to read the data into a 3 dimensional vector so it can be used by ANN or further processed in some way.

# 3/02/2017
#### 10:00am - 12:30pm
Trying to figure out how to reshape all images to the exact same size without too much distortion, looked into b-splines cubic, linear and other transformation techniques to see if any of them might be a good candidate. Also looked at the tutorial further to understand it better, including things such an zoom interpolation, marching_cubes, and the techniques employed to separate lungs out from other tisssue.

# 3/14/2017
#### 10:00am - 12:30pm
Looked at how the dicom library read in the dicom and realized that my assumptions on the array shape were a little off, SciPy and NumPy documentation sites were offline so trying to implement 3d interpolation will have to be done later, in the meantime started looking over 3d interpolation tutorials and printing out the shapes of a few of the files to see what they should be normalized to.

# 3/16/2017
#### 8:50am - 11:20am
Scipy and Numpy documentation are back up, which makes finding the correct functionality to interpolate a 3d array to the correct dimensions fairly trivial now. Wrote a function to set all preprocessed information to the exact same 3d shape for the ANN, started running it over all the test data and will allow it to continue to run until I get back from work later tonight, hopefully it will have gotten through all the files, python is pretty slow for this kind of work.

# 3/19/2017
#### 11:00am - 2:00pm
Fixed some issues with the preprocessing python code after I noticed some of the data didn't look right, tracked it down and found out I accidently put some operations out of order. Modified the C code to take a directory name and integer instead of the exact file to make it easy to loop through, and flattened out the array it returns so the ANN can use it effectively. Re-ran the preprocessing on the sample data after.

#### 8:00pm - 11:00pm
Talking with the group on slack about what everyone was doing and getting caught up on recent events, trying to troubleshoot and get code working on eachother's machines and writing the report that's due tuesday.

# 3/25/2017
#### 1:00pm - 3:00pm
Looked over the azure links and started familiarizing myself with all of the different options, looked through the user groups and resources, resource groups, vm's, scale sets, etc. And tried to figure out what kind of permissions were available. Read about scale sets and how the different azure resource groups work.

# 3/26/2017
#### 9:00am - 4:00pm
Set up ssh to correctly get into azure after eric set up the scale set and gave us access, looked at block usage for files and installed emacs on the server. Began working on writing the pre-processed files into binary and then reading them back out in c++ in order to save space on azure/eos. The files right now are a bit too large, this should cut the size of them into ~1/8th of their current size.

# 3/30/2017
#### 11:00am - 1:00pm
Was planning on sleeping until ~7-8am but I must still be sick because I slept ~13 hours. Ended up looking over the mpi code again and tried to think of ideas to reduce memory usage as we're using over 10gb when processing currently. Will continue to try to think of ways to reduce our input set or other ways of reducing memory so that the hidden layer can expand a bit.

# 4/4/2017
#### 8:00am - 12:00am
Looked over the code in azure and talked to Ron about how we might improve our results, read over his version of the pre-processing code to try and get an idea of what he's doing and asked a few questions about it. Researched the different ranges in HU values that might be a good match for lung tissue or cancer so that we can narrow down our threshhold values.

# 4/6/2017
#### 7:40am - 11:40am
Started working on using a integers to do floating point math instead of floats to save space, this took a couple hours but after talking to Ron he didn't think it would make a significant impact or be worth the refactor so I dropped it. Discussed a few ideas on how things might be improved but due to time remaining on the project we left off not really finding anything decent to implement. Then ate a lunch before heading out.

# 4/8/2017
#### 9:00am - 12:00am
Took the outline for the poster Mark had and filled it in, added sections about pre-processing, issues, neural networks, etc. along with some visuals to go along with them, it's done now except for the "resources" and "results" section which will be filled in with any online resources we used and the final result submissions that are due soon respectively.

# 4/9/2017 - 4/13/2017

#### Uncertain
I've done some work over the last couple of days on the presentation, paper, research into the different forms of neural networks and messed around with some ideas for the projects. Most of these were in 30 minute blocks, and I forgot to update as I did them. I'll try to update small blocks more frequently but for this instance I'm just conglomerating them into this block, they total roughly ~4 hours.