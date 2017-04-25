## Running total: 94 hours, 30 minutes  

## 1/10/2017  
~5 min  
Met with the group in class and said that we should all post our schedules on Slack so as to come up with a time to call Eric on Skype. Posted my schedule to the team Slack channel.

## 1/11/2017  
~5 min  
Emailed Reese to ask him about his schedule, as he had not responded in Slack.

## 1/12/2017  
~5 min  
Discussed schedules on Slack in order to come up with a time to call Eric on Skype. Told Ron what Reese's schedule was from the email he sent me the previous night. Ron sent an email to Eric to set up the Skype call.

## 1/13/2017  
~5 min    
Responded to Ron's email confirming a Skype call with our corporate contact, Eric, and the rest of the group for Monday at 4:00 p.m.

### 1:00 p.m. - 1:45 p.m.  
Joined GitHub organization created by Ron. Created a repository to be used for the project and created a wiki page for my journal. Installed ZenHub for Firefox on my home computer. As of now, I'm am unsure what to more do with it. I'm not entirely sure if this is how the journals are supposed to be done, as Ron created a separate repository for his own journals. Asked him about it on Slack. Created my journal and added everything up to this point.  

## 1/14/2017  

### 4:15 p.m. - 4:45 p.m.  
Composed a rather long email introducing myself, my interests, skills, etc. to the group in response to Ron's intro.  

## 1/16/2017  

### 3:00 p.m. - 4:00 p.m.  
Set up Skype and Skype for Business in preparation for a conference call with Eric. Spent most of the hour in the chat room with Ron and Reese brainstorming ideas for the project. We are leaning towards a machine learning project, but haven't decided on specifics

### 4:00 p.m. - 5:00 p.m.  
Conference call with Eric and the rest of the group on Skype. We discussed the major problems with machine learning, such as gathering and curating data. Eric said he would talk to some of his colleagues with experience with machine learning to see if they had any ideas that could reasonably be done in 3 months.  

## 1/18/2017  

### 6:00 p.m. - 10:00 p.m.  
Worked on our prospectus document remotely, communicating over Slack with the group. We did a lot of brainstorming, as we are still not certain what we are doing for the project. Ron and Reese are pushing machine learning project ideas. I'm willing to try it, but I know absolutely nothing about it. I expressed my concerns that all of the proposed ideas were not feasible with our skill level and time constraints.  

## 1/20/2017  

### 2:00 p.m. - 2:45 p.m.  
Completed git bootcamp and uploaded screenshot to the GitHub repository.  

## 1/25/2017  

### 10:00 p.m. - 12:00 a.m.  
Discussed additional project ideas with Ron on Slack.  

## 1/27/2017  

### 9:30 p.m. - 10:30 p.m.  
Discussed project ideas presented by Eric with the team. Finally settled on a Kaggle competition as our project. Read details about the competition adn requirements, signed up on Kaggle and created our team on Kaggle.  

## 1/28/2017  

### 6:30 p.m. - 6:35 p.m.  
Added my thoughts to a discussion on Slack about what programming languages should be used. I have some experience with R and Python, which were possibilities.  

## 1/30/2017  

### 5:30 p.m. - 12:00 a.m.  
Worked on the feasibility study with the group. Downloaded and attempted to run the sample code from the Kaggle page, but was unable to due to corrupted sample data which took several hours to download. Will need to re-download and attempt later. Did get all necessary libraries and environments installed and working, though.  

## 2/18/2017  

### 3:30 p.m. - 10:30 p.m.  
Downloaded, installed, and configured the necessary libraries and tools to run the ANN that Ron created: OpenMPI and nvcc. Also configured and installed the open source library Imebra to work with DICOM files. Compiled and ran the Imebra example that Reese created. Compiled and ran Ron's ANN. Read through some articles linked by Ron in the Slack channel about Artificial Neural Networks and attempted to step through the code to understand how it works. Set up all the libraries mentioned above on my laptop as well, as it has two nVidia 750M graphics cards that support Compute Capabilities 3.0, a requirement for the cuDNN library from nVidia that Ron wanted to try to use. Discovered that the provided password for the 66+ gig compressed archive containing the full Kaggle data set does not work. I am currently re-downloading the data set, and will try again in the morning.  

## 2/19/2017  

### 4:00 p.m. - 6:30 p.m.  
Was finally able to get the data successfully extracted. Turns out there was an issue with 7zip on Linux, so I had to extract it in Windows. I wasn't able to do much while waiting for it to extract aside from talk with Ron on Slack, since I needed to be in Linux to work. Extraction took about an hour and a half. Once that was finally done I spent about a litte more than an hour writing a bash script that separates the testing set and the training set.  

### 7:00 p.m. - 5:15 a.m.
Started work on a new branch to create a feature vector for a DICOM image file. Did some research into different methods of pre-processing the data. Unfortunately every example I could find was in Python, I'll have to talk to the group about maybe doing a little bit of Python work. Worked with Ron to get our GitHub issues and milestones set up the way they should have been a while ago. Ron and I wrote the sprint 1 report collaboratively on a Google doc, then I copied it into the wiki. Extensive Slack communication throughout the night.  

## 3/17/2017  

### 10:30 p.m. - 4:30 a.m.  
Worked through the preprocessing code that Reese did and tried to follow through the tutorial that he followed on Kaggle. Running the code was extremely slow, so I started work on multi-threading the python code. First I had to learn how to do multi-threading in python. I made some progress, but there's a bug with the multithreaded python code I never quite worked out.

## 3/18/2017  

### 6:00 a.m. - 10:00 a.m.  
Continued working on multi-threading the preprocessing code. I came to the realization that even with all 6 cores of my home desktop running, it would take over 12 hours to process all the data, so I gave up on multi-threading the python code itself. Instead I rewrote it to only process a single patient specified via command line input rather than the entire directory of patients. That way I could create a bash script to run it. It was my intention to take a page out of Ron's book and create a bash script to run on all of the arch/eos/datacomm machines.  

### 7:00 p.m. - 12:00 a.m.  
Brought the stage 1 dataset to the arch lab on my portable hard drive so that I wouldn't have to worry about transferring the data over sftp or redownloading it. That didn't work out so well - CentOS can't read the NTFS file system on my portable hard drive. I was able to transfer over a few gigs with a flash drive for testing purposes, though. Set up SSH keys and created a bash script to run on all available lab machines (it checks for users other than myself before using the machine). By virtue of creating a new process for each patient, it is effectively multithreaded as well, albeit inefficiently. Quickly ran in to problems with the output data surpassing my quota, even with only a tiny portion of the data set.  

## 3/19/17

### 1:00 a.m. - 3:30 a.m.  
Went home and created a single machine multi-threaded version of the script I wrote previously, so as to at least get some of the data preprocessing done overnight. Reformatted my portable hard drive in to another file format and recopied the data to it (well, it's running now anyway...)  

### 4:00 p.m. - 9:00 p.m.
Work more in the labs to get the preprocessing parallelized. Rather than trying to copy the whole data set to my EOS account, I instead wrote a script to copy 1 patient to my EOS account from my external hard drive, then fire off a process to run on one of the lab computers to run preprocessing on it, then move the output back to the external, then delete the local copy of the patient data. I still ran into some problems running into my quota, but I'm fairly certain it's just a synchronization issue (every computer in all 3 labs sees that I have a little space available and tries to copy something all at once). Hopefully I won't have to go much further with this batch-wise thing if we can get a dedicated partition or directory on EOS to work from. I intend to talk to Lawrence about that this week. As is it's a good proof of concept that the preprocessing can indeed be parrallelized.  

### 10:00 p.m. - 1:00 a.m.
Merged and finalized branches for sprint 2 and worked with Ron and Reese to write the sprint 2 report.  

## 3/20/17  

### 7:15 p.m. - 8:00 p.m.  
Quickly threw together the start of a presentation. Waiting on Reese and Ron to become available to flesh it out.  

### 10:30 p.m. - 10:50 p.m.  
Did some more work on the sprint 2 presentation once Reese and Ron were online.  

## 3/21/17  

### 1:00 p.m. - 1:45 p.m.  
Cleaned up some disk space on EOS and copied over a handful of patient files and left them there for testing remotely. Sent Lawrence an email about  getting some space on the network.  

## 3/22/17  

### 1:00 p.m. - 6:00 p.m.  
Reworked the original preprocessing script that I had made to run on all the lab computers. Changed it to dynamically check for other active users during execution rather than just getting a list of available hosts at the start since some computers might open up during execution and new users might log on to machines that I was using. Also updated the script to make more efficient use of resources by limiting the number of active threads on a given machine - too many threads could force the machine to start using swap space, and there's no need to have more threads than there are cores available anyway. Theoretically if I had access to enough space on the network to store the data on all machines were available, it could process all the patients in under 10 minutes. Realistically it likely would run into a bottleneck from the hard drive read/write speeds before that, and all the machines are never available anyway.  

### 7:30 p.m. - 10:30 p.m.  
Made the same changes to the batch processing version of my preprocessing script as mentioned above, and went in to the labs with my portable hard drive to test it. Batch size is limited to about 40 patients at a time which means 2 roughly 2 hours to complete preprocessing of the entire data set. I ran it for about half an hour and got 1/4 of the data set processed so that's not just an estimate. I didn't bother letting it go through the entire dataset because Ron and Reese were discussing changing the preprocessing algorithm on slack.  

## 3/23/17  

~15 minutes  
Ran into Lawrence and asked him about getting additional storage on EOS. He said he'd respond to me previous email.  

## 3/24/17  
~15 minutes  
Swung by the lab to see if I could access the research drive and the files Ron but up there. I could not. Sent Lawrence an email about it.  

## 4/3/17  
### 9:00 a.m. - 12:00 p.m.
Drove downtown to meet up with Eric and Ron. Mostly we just chatted and got to know Eric.  

## 4/7/17
~2 hours  
Got started on the poster for PCEC Project day.  

## 4/9/17  
### 5:00 p.m. - 6:30 p.m.  
Merged the work the Reese and I did separately into the preprocessing branch, resolved conflicts, then merged into main. Tried to test it to make sure it all still works but apparently I no longer have permission to access the data on the eos /research drive. I don't think this particular bit of code is in use anyway.  

### 7:30 p.m. - 11:00 p.m.  
Wrote up the Sprint 3 report. Started working on retroactively creating issues for Sprint 3 so that we can actually generate a burndown chart for this sprint.  

### 11:30 p.m. - 12:00 a.m.  
Finished creating issues on GitHub  

## 4/11/17  
~1 hour  
Finished up work on the PCEC project day poster  

## 4/21/17  
### 7:00 a.m. - 7:15 a.m.  
Printed out, signed, scanned, and email the IP waiver and Sponsor Acceptance forms to Eric.  

## 8:45 p.m. - 9:15 p.m.  
Wrote up a title and abstract for the project. Turns out Ron already did it.  

## 4/24/17
### 2:30 p.m. - 4:00 p.m.  
Got started on the final report. Created a Google doc and shared it with the team.

### 5:00 p.m. 10:45 p.m.  
Finished the final report and uploaded it to the wiki. Worked on the presentation slides for the final presentation, and wrote and practiced what I was going to say for the lightning talk. Discussed how we were going to do the video and figured out what software we were going to use to record it.  

## 4/25/17  
### 1:30 p.m. - 3:00 p.m.
Met up with the group on campus and made the video