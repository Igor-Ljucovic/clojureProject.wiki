## User Instructions

Answer the IT Role Compass app's form questions and see which IT job positions (if any) fit you the most.



## Why Users Might Want to Use This App

There are numerous web apps and websites that have the intention of helping users decide which career path suits them the most, but the recommended career path is often too general. By that, I've meant to say that instead of a specific job position, the user would be given a field of study, such as medicine, psychology, or the IT industry.

So imagine a user deciding to go to university and having to decide which exact major to study. They know that it is going to be in the IT field, but they are stuck between 3–5 options that make the most sense to them, yet they just cannot decide. This is where our app, **IT Role Compass**, comes in, helping users get the more precise answer that they need.



## About the Data Used for This App

However, there is a reason that there are not many apps that specialize in recommending specific job positions — there is not enough high-quality data for machine learning models. Most companies have no reason to collect the type of data required for this kind of prediction: how much their current IT workers liked doing certain tasks, how good they were at them before starting their current position, their character traits, or how satisfied they are with their job (which is important for determining whether an observation should be included, as we want to recommend the most satisfactory job possible to users).

Usually, companies only collect data about their employees’ salary, age, job position, gender, and location, since they do not have a strong incentive to gather the type of data our app requires.

There was only one dataset we found online that even closely resembled what we were looking for. The dataset contained information about how skilled IT employees were in other IT fields they had worked in at some point during their careers. The scale was qualitative, with six possible values:  
**"Not Interested", "Beginner", "Poor", "Average", "Intermediate", "Excellent"**.

However, the scale itself was ambiguous — for example, it was unclear whether *"Beginner"* was better than *"Poor"*, or whether *"Intermediate"* ranked higher than *"Average"*. Additionally, *"Not Interested"* does not represent a skill level at all, but rather a preference.

The dataset lacked multiple IT job positions, likely because the company did not have employees working in those fields (e.g., game development or mobile application development). It also did not contain any information about job satisfaction, making it impossible to determine which observations should be excluded. Furthermore, there was no data regarding broader personality traits, such as MBTI, Big Five traits, or proficiency in specific school subjects.

Some similar job positions were merged into a single category (e.g., *"Information Security Specialist"* and *"Cyber Security Specialist"*). Non-IT job positions, such as *"Project Manager"*, were removed. A low data quality job position, *"API Specialist"*, was also removed. Additionally, some columns were renamed to use more general terminology.

Special care had to be taken when merging job positions (the target variable). Although merging can improve machine learning evaluation metrics, it may reduce the usefulness of the predictions for users. For example, *"Software Engineer"* and *"Software Tester"* achieved precision values of only 0.71 and 0.75, respectively, which is significantly lower than for other IT job positions. This is due to the highly overlapping skill requirements of these two roles. If these positions were merged, users who are torn between these two options would lose valuable information needed to make an informed decision.

The image below shows how the original dataset was transformed before being used in the machine learning algorithm, as well as the resulting evaluation metrics.



![Job Roles Dataset Transformation and Evaluation Metrics](https://github.com/user-attachments/assets/d741bb61-8959-4028-9779-510e601732cf)
