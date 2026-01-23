## User instructions

Answer the IT Role Compass app's form's questions and see which IT job positions (if any) fit you the most.



## Why users might want to use this app

There are numerous web apps/web sites that have the intention of helping their users decide which career path suits them the most, but the recommended career path is often too general. By that, I've meant to say that instead of a specific job position, the user would be given a field of study, such as medicine, psychology, or the IT industry. So imagine that user deciding to go to university, and having to decide which exact major to study. They know that it's going to be in the IT field, but they are stuck between 3-5 options that make the most sense to them, but they just can't decide. This is where our app, IT Role Compass, comes in, helping these users get the more precise answer that they need.



## About the data used for this app

However, there is a reason that there isn't many apps that specify in recommending specific job positions - not enough high quality data for machine learning models. Most companies have no reason to collect the data that is needed for this type of prediction - how much their current IT workers liked doing certain things, and how good they had been at them before they started working on that position, some of their character traits, how satisfied they are with their job (to see if the observation should be included, because we want to make sure to recommend the most satisfactory job possible to our dear users). Usually, companies only collect data about their employees' salary, age, job position, gender and location, since they don't really have a reason keep the data that our app needs. 

There was only 1 dataset we've found online that even closely resembled what we were looking for - the dataset had data about how good the IT employees were at other IT fields that they had to work in at some point in their career. The scale was qualitative, with 5 possible values ("Not Interested", "Beginner", "Poor", "Average", "Intermediate", "Excellent") - with it even being unclear whether "Beginner" was better then "Poor", or if "Intermediate" is better then "Average", and with "Not Interested" not even being related to how good someone is at something. They lacked multiple possible IT job positions - probably because their company didn't have any employees in that fields (i.e. game dev or mobile app dev). The dataset also didn't contain info about how satisfactory the employee found their jobs, so we couldn't know which observations to ignore. The dataset also didn't have any info about broader personality traits of their employees (i.e. MBTI, Big 5, how good they were at certain school subjects). 

Some similar job positions were merged into one (such as "Information Security Specialist" and "Cyber Security Specialist"). Non-IT job positions (such as "Project Manager") were removed. Low data quality job position "API Specialist" was also removed. Some columns were also renamed to a more general name. We have to be careful when merging job positions (target variable) because even though it can increase the machine learning evaluation metrics, it might make the overall prediction results less useful for the user (i.e. "Software Engineer" and "Software Tester" only have 0.71 and 0.75 precision respectively, which is significantly lower then other IT job positions, but it is because these 2 positions require very similar skills. If we merge these 2 positions into one, then all the users who are torn between which one of these 2 positions makes more sense for them, will lose valuable information for their decision). 

The image below shows how the starting data was transformed before being used for our machine learning algorithm, as well as the evaluation metrics.

<img width="1386" height="1336" alt="job roles python" src="https://github.com/user-attachments/assets/d741bb61-8959-4028-9779-510e601732cf" />



## About the design decisions

The code follow Bozhidar Batsov's Clojure style guide. Just like any other style guide, it gives us a rough idea of how code should be formatted, I generally followed it, but in some contexts where slightly different formatting made more sense, I formatted it how I felt made more sense.

The expert system weights were inputted by me and not by an actual expert in the field. The logic of the expert system is still the same though, and the weights should that I've set should be pretty similar to the ones an expert would've preferred.

Even though the machine learning algorithm uses different data then the expert system, I made it so that the app automatically translates data from expert system's to machine learning algorithm's data because it would annoy the user too much if they had to enter very similar data twice.

The expert system and machine learning algorithm cannot really be compared since they predict different IT job positions (because the online dataset isn't perfect)

I used Midje framework for testing, there are test for almost every non-trivial function. If you don't fully understand what a function does, you can look at the test and get a better idea by looking at its input and output, or the comment explaining the process (if there is a comment for that function).

The UI is nothing special, its a CLI app, but if it was a web app, it would basically be the same thing, but with a pretty interface and more easily accessible. I focused much more on the quality of code and making good architectural decisions then I did on the UI. 20% of the time spent coding, 80% refactoring the already existing code to perfection. Here's what the app looks like in the CLI:


<img width="968" height="1458" alt="drugi deo" src="https://github.com/user-attachments/assets/12277c70-e658-43a5-9ad7-050b009e68e0" />