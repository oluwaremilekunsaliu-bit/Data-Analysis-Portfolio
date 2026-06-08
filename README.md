# Data-Analysis-Portfolio
Agent Performance Bonus Analysis

BUSINESS PROBLEM

There has been multiple discussions on the several ways to keep on top of the overall well-being of staff and to maintain business success. The company came up with a bonus scheme to reward high-performing agents. They came to the conclusion that rewarding top performers is crucial for sustaining motivation, raising client satisfaction, and promoting business success.
The main measure of the bonus scheme is to find the top three performing agents from each team to be rewarded based on their consistent success across set criteria, with the goal being to influence agent behavior over time to grow good habits within the business which are directly related to improved performance across the board.
 
That habitual high performance will eventually lead to better client and customer service, increasing the reputation of the business which, in the long term, leads to increased profit. 
Each team was instructed to collect and analyse their team member’s performance data.
As a team representative, I was tasked with analysing our team's performance data to identify the three high-performing team members as beneficiaries of the bonus scheme using the team’s performance data over a 3-month period.

As a team, we discussed how this analysis would be done using Looker to rank agents according to their performance since the data is already structured, with the final decision based on objective, and data-driven insights. We concluded the meeting with a commitment to using the analysis to create a transparent, merit-based process that would not only reward top performers but encourage others to improve and increase their chances of benefiting from these scheme. This analysis would also enhance on-going training and development plans that is being consistently carried out within the team creating a safe and secure work environment for all.

To further encourage the need for everyone on our team to create a safe working environment, using data analytics, we can create processes and resources that focus on data-driven insights into workplace trends, risk identification, preventative measures, and employee wellbeing, including: data collection mechanisms, training programs, dashboards visualizing key metrics, and regular reporting to highlight areas for improvement; all while ensuring data privacy and security through robust governance practices. 

TOOLS USED

Googlesheet, Looker Studio

My Approach

The data I used for this analysis is structured which refers to information organised in a predefined format typically within tables, rows, and columns. It is highly organized and easy to process making it suitable for quantitative analysis and decision-making. It highlights three key metrics, each of which is stored in a structured format, with clear definitions for each field.  These are Average Hold times, Average Wrap Time, and Average talk time which would be used to determine their AHT (Average Handling Time). This data is sourced from internal systems that track performance over time, ensuring consistency and reliability. Using this structured data eliminates uncertainty and facilitates sound statistical analysis, which is in line with the objective of offering fair, impartial, and data-driven rankings of team members for the bonus plan. 

The data  was given to me with consent by my manager after ensuring all necessary compliance with all data privacy regulations. Following the ‘Privacy By Design’ principle, to begin my analysis, using Google sheets,  I anonymised agents' identities using unique identifiers for any data linking. Dealing with employ data I had to consider the ethical ramifications, it was important to anonymise agents in a case of exposure to wrong employee.  Without considering these aspects, there could be potential for data breaches which in turn could ruin the reputation of the business.

To also avoid any form of bias, the data establishes clear, concise and objective performance metrics that are consistently applied across all employees on the team. Which means evaluations are based on measurable performance. The process to which this data is sourced is also regularly reviewed to identify & immediately address potential biases. Adhering to the above practices ensures continual fairness and minimizes all forms of Biases.

All through the process of this project, I made sure to comply with our organisation's principle of ensuring that Personal Data is processed in accordance with the seven Data Protection Principles to follow the GDPR law ensuring that employee data is processed with lawful, fair and transparent practices, making sure there's no bias or misuse in the bonus qualification process.

I made sure to maintain clear communication with my team, receiving inputs, guidance, and feedback from my manager at every stage of this analysis process. This showed utmost professionalism and transparency. I also ensured a secure working environment by adhering to our organisational security policies with data stored and processed using secure systems such as Google sheets and Looker following company security policies.

Problem Solving & Identifying Root Causes

Since performance is being evaluated based on  Average Hold times, Average Wrap Time, and Average talk time, I needed to calculate each agent’s AHT (Average Handling Time) with AHT Target being (700 maximum). I saved and downloaded the anonymised data from google sheets using the CSV format. 
 
Importing the Data: 
 
I began this process by importing the anonymised data (csv) into Looker Studio from a secure drive on our company system.
 
Data Sets: I ensured the data sets have the following fields: Average Talk Time, Average Wrap Time & Average Hold Time and the total number of calls taken. I did this by populating the metrics field with these data sets

Calculating the AHT(Average Handling Time) : 

To identify the AHT for each agent, I added a calculated field from the Data Source Menu and named it (Average Handling Time (AHT)). I entered the formula: (Average Talk Time + Average Wrap Time + Average Hold Time /Average Total Calls).

Visualizing the AHT Data: 

Using the table chart I dropped the calculated field in the metrics field with the AHT calculated field created.

Before ranking the top 3 agents, I needed to first visualize the agents that meet the AHT target of (700 maximum handling time) and those that don’t meet up with this target . This will help identify and spot agents that would be needing coaching and development after identifying key areas where help is needed. I did this by applying a filter to show all underperforming agents. I created a filter in the data source menu and using the Built-in filter in charts I selected my table visualization, I clicked ‘add a filter’ (on the right panel under Data), then I clicked ‘create a filter’ and then I set the conditions to include (AHT (calculated field) - Condition: Greater than (>) and value: 700, lastly I saved the changes. I now have my data to show the list of underperforming agents.

Rank Agents Based On AHT

Finally, to find the top 3 agents with the lowest AHT(Average Handling Time), I created another calculated field with the formula: RANK() OVER (ORDER BY (Average Talk Time + Average Wrap Time + Average Hold Time /Average Total Calls). Now I applied filters to show only Rank <3 to display the top performers. 

OTHER INSIGHTS

This performance analysis project revealed that a total of eight agents are underperforming and not meeting up to the AHT target which would ultimately have an effect on our AHT as a team. Identifying this would help the team come up with a plan towards giving extra support to these agents to help them perform better. 

I recommend speaking to each of them to gather more insights on what they struggle with on a day-day basis on the calls that will help decide on the best approach to uniquely help each individual according to their personal struggles and method of interaction. We have decided that these would form a basis of one of our upcoming projects as this project is for the main purpose of identifying the top three performing agents on our team. 

CONCLUSIONS

In conclusion, the comprehensive analysis of our team’s performance metrics has successfully identified the top three performing agents who have consistently performed in the three key areas: ( Average Talk Time, Average Hold Time, and Average Wrap Time). They have not only met the AHT target but surpassed this benchmark ranking between AHT score of 179.27 and 435.09, they have demonstrated exceptional efficiency and constant dedication to their roles.
 
Acknowledging and recognizing these top performers is consistent with the company’s mission to promote excellence and ongoing development. We hope to inspire all team members to pursue greater performance standards by recognizing their contributions through the bonus incentive program, which will ultimately improve the overall quality of our services and client happiness. 

To further encourage the need for everyone on our team to create a safe working environment,  the educate others on building a productive, safe, and secure working environment using data analytics, you can create processes and resources that focus on data-driven insights into workplace trends, risk identification, preventative measures, and employee wellbeing, including: data collection mechanisms, training programs, dashboards visualizing key metrics, and regular reporting to highlight areas for improvement; all while ensuring data privacy and security through robust governance practices.

This project has taught me how crucial data-driven decision-making is to our performance review procedures. It guarantees that incentives are distributed according to quantifiable, objective standards, encouraging equity and openness among team members. I have also learnt how important it is to work with data integrity, practice best data ethics, and the importance of creating data visualization that is in accordance with the principles that govern Personal Identifiable Information (PII) which I intend to continue to integrate into my day-day work. I have also been able to refresh my knowledge on our company’s requirements as to the policies & best practices when it comes to data handling and processing. I have done this by going through some of our data policies and taking mandatory training.

<img width="944" height="786" alt="image" src="https://github.com/user-attachments/assets/826ab06d-2536-468b-a469-fab004fb6656" />

<img width="944" height="607" alt="image" src="https://github.com/user-attachments/assets/d0a924d6-d3ed-41e7-ab05-a8244ee92dfd" />

<img width="944" height="578" alt="image" src="https://github.com/user-attachments/assets/ad0df754-6567-4c8e-a20e-a5bbbd680dde" />

<img width="944" height="520" alt="image" src="https://github.com/user-attachments/assets/70856c70-bb4d-4736-bae6-f62fd1d645ed" />


