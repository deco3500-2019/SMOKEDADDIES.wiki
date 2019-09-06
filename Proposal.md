# 1.0 Introduction
Most people have experienced being late. This isn't something you should be ashamed of, it happens to everyone and sometimes you just can't help it. There are many solutions to help people who are always running late, whether this be setting an alarm clock to remind you when to leave, or even setting your clock forward 10 minutes. Another example that helps people work on their tardiness is rewards, for example this subject has a reward system for users who arrive to class on time compared to those who arrive late. To help encourage people to be on time, we aim to intervene this behavior by designing a system that notifies others when people are late. While notifying people other class mates are able to bet on people being late prior to the class, hence if they bet right they get a reward. However if the person who was bet on arrives early or on time, benefits from the bet being placed on them. We intend on using this method as a way to bet on each other which enforces users to prove others wrong by arriving to class on time. The main demographic for this system are university students, but other people may be listed as target users in the future. Therefore, the problem space aims at correcting university students tardiness. Through the interaction design of this system, it will intervene and amend the late behavior of the target users, and finally reinforce the good habits for the target users. The main way to create a habit involves three steps. An Article [8] mentions that one technique to creating a habit involves three steps (shown in figure 1.1). This can be summarized as good feedback and rewards strengthen new habits.<br><br>
![Figure 1.1](https://user-images.githubusercontent.com/33112883/64347045-96e65680-d036-11e9-9940-b31e18009fa7.png)
<br><p align="center">(Figure 1.1 The Route for Building a New Habit)</p>

For example, some reward functions are used to encourage users, or mutual supervision between users and users to interfere with being late. The context of this application is set to be at universities before the user walks into the lecture room. This system aims to solve the late arrival problem for university students by creating new healthy habits.

# 2.0 Domain Space
For this domain, we mainly aim to find out the relationship between lateness behaviour and how to amend this bad behaviour, when the university student comes through the classroom if students late or not. And that is our design context as well. The problem space is that we want this product to amend the behaviour of lateness. We aimed to find out some effective information can solve the problem space. The domain background research results could find below.
<br><br>The domain to be focused on is that of human behaviour, though more specifically tardiness in university students. Throughout the research it has been found that this is a prevalent issue, one that is very detrimental to students that allow themselves to be affected by this. Studies have shown that if a person is aware that they are late the chance of an unexplained absence is greater than an explained absence [9], which means that there is a lack of incentive to attend for that day once late. This paper went on however to explain that stimulation within the workplace had a direct correlation to lateness, where highly engaging environments boast lesser numbers of late employees. The method to do this is with an abstract incentive (to be described within the Design Opportunity section), hence changing the behaviour of all the tardy students.
<br><br>From the lateness behaviour itself, the interesting thing is that the results that we found, the something would provide people positive or negative influence to reduce the lateness behaviour. Research [2] pointed out minor penalties could not reduce the lateness. But the reward system like the token economy [3] and wellbeing [10] could reduce the people lateness. So the design to the next step, maybe we would focus on the reward features designing, and to test those features whether the reward is good for reducing lateness same as the research results. May the reward or make target users feel the wellbeing are the trigger as the way to building no lateness behaviour. For this mobile application product design, that needs to include those positive influence as the trigger for the target users to reduce the lateness behaviour and design other features to reinforce these bad habits. And there is another literature [4] showed that potentially important implications for individuals, meetings, relationships, groups, and the organization. Therefore, lateness behaviour itself is really important to all different types of people.
<br><br>Due to the statement claimed at the end of the last paragraph, lateness is important for the different types of people. There may be a barrier for this domain because we haven't found enough literature or article could tell us the relationship between the university students (the target users for this product design). All of the research results for this domain, the research target people are before the university or working except for the university students. But this issue may be a kind of design opportunity for this product design, and this would be shown in the next section (Design Opportunity Section).


# 3.0 Design Opportunity

The specific design opportunity we have chosen to explore is a social pressure system on late students. Initially, we were thinking of designing a system which publicly shamed users on a social network for being late. However, feedback on this idea suggested that those people would avoid turning up, as they would prefer to be absent than to be shamed for being late. 

It was suggested that a more approach should be explored. With this, one person suggested that she sometimes places bets with colleagues on which member will be late. The bets made are often small and insignificant, perhaps a snack from the vending machine or even just an ego boost. Expanding on the gambling idea, it employs both a gamification and rewards system to encourage people to arrive on time. We thought this was a great idea and wanted to expand upon it further using social and mobile technologies.

As stated in the research conducted in Nigeria with the token rewards system for school students [6], a tokenized rewards system saw benefits in student punctuality. As it was a successful experiment, we are keen to integrate a token reward system in our own implementation.  

At this point, we have already visualised a potential design opportunity which could help to solve this issue. Our solution will be a called LateBet, and it will be a Slack Bot (An application on the Slack platform. We decided to choose Slack as it is generally the premier choice across classes as a communication platform, and is acceptable to use during class. Twitter was considered as a potential platform also, but has far lower numbers of users and is not prominent as a social platform for classes. Facebook was also considered as a platform, but now represents a more personal social network. We think that it would be a difficult platform to develop on and want to keep the boundary between work and school.

That being said, the platform will allow users to place bets on a colleague being late via chat commands to the slackbot. An example command may be “@latebet place bet @John Smith late to U01 for 10 points. In other words, the person thinks that John Smith will be late to his studio class, and is betting 10 points on it. This is what a potential bet on a colleague may look like. If John were to be late to his class, the person who placed the bet would be awarded 10 points subtracted from John’s points pool. However, if John were early or on time to his class, John would be awarded 10 points from the person who placed the bet’s points pool. 

To put it simply, the system would consist of a zero sum points system. Users may potentially be assigned 100 points each, and the points would transfer between each user for each bet. There will be no points added or subtracted from the points pool. This is to reduce the complexity of the platform and the potential for cheating.

It is difficult to get into the specifics of how exactly the system functions until we conduct more research into the platform and conduct user testing into primitive prototypes. One issue we are facing is the verification system of who is late. One potential solution is the assignment of a dealer or moderator. We also think there may be other solutions such as a QR code or pass phrase which has to be entered in order to be verified.

We plan to implement this solution by starting with a low-fidelity prototype written in Python. This prototype will be a simulation of the platform and will contain all of the features we plan to implement. Once we have improved and refined this model into a robust system, we will begin implementing this solution using the Slack API. This should be achievable and easy with the bulk of the system architecture being designed in the low-fidelity prototype. The development of this will lead to an MVP, which in our case we hope is a fully functioning Slack bot/application.

We predict that this platform will have a positive effect on this issue. We predict that the gamification element will encourage students to be early and that it will also encourage colleagues to get to know their peers better. We also think that the points system could be used as a competition for the end of the semester, perhaps a free pizza for the person with the most points. This would introduce a friendly competitive nature into attendance. These are our predictions, and will be interesting to see whether or not they end up being correct during the development of the project.





# 4.0 Plan of Work
* Initial Requirements & Design (Week 8)
  * Have the Problem/Domain Space established before week 8
  * Separating the design into parts :
    * Platform
    * Negative system
      * Shaming system for the lateness
    * Positive system
      * Reward system for earliness
* Prototype & Evaluation (Week 10)
  * Wireframe for the concept
  * User Experience Surveys
  * User Experience Observational Studies
  * Addressing the problem/flaws with the design
* Iteration & Evaluation (Week 11 & 12)
  * Minimum Viable Product (MVP)
  * Conduct additional User Experience Research
* Final Prototype (Week 13)
  * Focus on visuals, last-minute usability changes



| Week | Task | Methods | Estimated Date |
| ------------- | ------------- | ------------- | ------------- | 
| 8 |Further research into the topic.| Observations, Interviews | 9/09/19 |
| 8 | Collate data from interviews to present for standup.| Documentation | 13/09/19 | 
| 9 | Stand up & Progress report | Presentation | 16/09/19 | 
| 9 | Analysis of feedback from stand up | Analysis | 17/09/19 |
| 9 | Begin development of basic prototype | Python | 18/09/19 |
| 10 | Test Prototype | User Interviews | 23/09/19 <br> 26/09/19 | 
| 10 | Make refinements to basic prototype | Python | 27/09/19 | 
| 10 | Test and finalise basic prototype | User Testing | 03/10/19 |
| 11 | Begin development and implementation of mvp | Slackbot API | 04/10/19 |
| 11 | Stand up and progress report | Presentation | 07/10/19 |
| 11 | Test MVP | User Testing | 10/10/19 |
| 12 | Refine MVP based on feedback | Analysis, Slackbot API | 11/10/19 |
| 12 | Test Draft MVP | User Testing | 14/10/19 | 17/10/19 |
| 12 | Create promotional material | Adobe Illustrator | 18/10/19 |
| 13 | Make final revisions to MVP | Slackbot API | 21/10/19 |
| 13 | Print promotional material | Print Shop | 21/10/29
| 13 | Present product at exhibition | Exhibition | Pending |



# 5.0 Team
## Nelson Gregory
Nelson is a hard-working individual who enjoys working on anything that gives him a challenge and making friends along the way. His strengths include graphic design, programming, presenting and team management and decision making. Nelson is very proficient in both Java and Python, having developed and worked on a wide variety of projects concerning networking, gaming and personal projects. He also has experience in C (Microcontrollers), SQL and Vue.js in addition to other common web languages. He is also able to think at both an abstract and practical level to envision solutions towards a problem, and how those solutions can be implemented. His main weakness is time management and punctuality. He generally manages his time well, but in some cases he is late and can leave things to the last few remaining days, requiring him to work hard right up until the deadline. He is working on this weakness and hopes to improve those habits during this course. Nelson also hopes to get out of his comfort zone by working with new technologies and creating a solution in an area that he is not experienced in. He also wants to leave this course with new friends as well as with an improvement on his team work and abstract thinking skills so that he can build upon those skills and relationships in his future endeavours.
## Russell Jackson
Growing up 4 hours west of Brisbane, Russ worked with many different types of people from many demographics. Old, young, passive, stubborn, left-wing, right-wing, old-fashioned, newer times, he’s had to hone his people skills to cater to and be able to communicate effectively with every one of these characters. With this came a better understanding of how people interact with the technologies they have around them and what drives them to either stop using it or break it. His main weakness, however, lies within my coding experience, where he’s capable of using different languages but not however being very proficient in many of them. Aspirations include gaining a better understanding of the various coding languages used to construct the prototypes and furthering his design ability. Russ’ responsibility within this assignment lies predominantly within the design and feedback area, as he lives within a residential college so there is far greater access to potential user testings.
## Dimitri Filippakis
Dimitri is a man whose sense of adventure and easy-going nature makes certain that his interactions in any social gathering are made useful. He has a wide variety of skills, in terms of technology; he knows C#, Java, Python, PHP, SQL and HTML (Javascript). In terms of design, he’s got experience in graphic design, and digital prototyping and more. His skills aren’t limited there, he’s outgoing, talkative, and can think on his feet. This allows for a perfect combination in allowing users to express their thoughts and bring them out of their comfort zone. Although this skill is great in some situations, it is also a weakness that Dimitri has. This talkative nature can also intimidate people and encourages them to just agree with what he's saying. His aspirations and goals for this semester are to learn alternative methods for gathering user feedback and data. With this, he aims to become stronger in developing systems that support all users needs. 
## Eddy Zhu 
Eddy Zhu is a third-year Information Technology student majoring in User Experience Design. Also, he has experience with UX/UI design, front-end programming, and back-end programming. The strength of him is visual design, including Illustrator and Photoshop. Also, he is familiar with using Unity to do a prototype or a game and using Premiere Pro to create a video. He is just a beginner for back-end programming, only familiar with JAVA and Python. Definitely weak in C and C++, only can write the simplest function by C and C++. In the progress of the project, he will do his best on his jobs and try to help other team members to finish their jobs, he wants to enhance his front-end programming skill during the prototype development and trying to know more about gathering information from user testing. The team collaboration is important for a project, thus the team needs to communicate with team members and helping each other during the project progress. In short, he hopes the team communicates with each other consistently and helping each other to present a “perfected” concept. 
## Bruce Zhu 
Good at the design, and enjoy the process of designing and the work of front-end whatever graphic design, UX & UI design, interaction design or physical computing design. Experienced on ESP32 for the Wifi module with the Arduino and coding it in the physical computing design. The weakness is the coding skills, especially lack the C language skills, but can coding by Python, Java and C#. Continue to improve the design skills level. To provide new and interesting ideas for this product from his view. And hope to work well with other guys in the group work. In the group work, do the work with the responsibility and will do not pass the responsibility to other guys if that is his responsibility.

# 6.0 SCORE Analysis
Strengths:<br>
* In regards to the team:
  * Some team members are habitually late and would be able to provide their experiences and reflections on the subject area.
  * Diversity in the team background. Team members are able to provide cultural insights into lateness as this may vary across different cultures.
  * Our team comprises of 5 team members, with skills ranging from front-end/back-end programming, database management to the UX/UI design. All the team members have experience in UX/UI design, thus we can process professional user-based research and user testing. Also, we can gather more users’ data from user testing based on the knowledge we learned.
Members of our team have great personable skills and will be great at interviewing users to understand their needs and concerns within the system.
  * Members of our team have great personable skills and will be great at interviewing users to understand their needs and concerns within the system.
* In regard to the project:
  * Abundance of technologies. The subject area is large in scale and many technologies are applicable.
  * Because our target users are university students, the testers of further user testing are easy to find. And they can provide more detailed results of the user testing because most university students have the experience of late.
  * Also collecting those data from the university testers, which will help us in refining our concept to appeal to the university students.
  * There are many existing concepts which have the same purpose of our project, thus providing us with plenty of resources in concept design.
  * These resources aid in the brainstorming and further refinement of our project development. The existing concepts also can insight us to fix our issues may faced during the concept development.
  * Those resources provide us with a deeper understanding of user behaviours and intentions when using the existing applications with the same purpose.
<br>Challenges:<br>
* In regards to the team:
  * Good teamwork is vital to a successful project and it is important that our team has a clear goal of the project in mind. But all the team members are from different majors and backgrounds, it is difficult to avoid the conflict within the team.
  * To encounter this, our team has the team contract with the communication agreement and a conflict resolution agreement, which can provide a way to deal with the conflict situation occurred.
* In regards to the project:
  * An area where little research has been done concerning the effects of lateness in an academic setting. Most studies conducted have been concerned with the workplace and productivity levels as opposed to academic results.
  * As the time of design and prototyping is quite short, there is not enough time to process deeper user testing and evaluation of the project. Also, team members may not have enough time to learn and develop the new skills required for the project.

<br>Options:<br>
* In regards to the team:
  * As mentioned above, the project has a time constraint, our team risks being unable to achieve part of our goals. Team members might not be able to learn and improve the skills they intended.
On the other hand, team members have the opportunity to gain new skills they never knew before and hone existing skills.
* In regards to the project:
  * Based on further research about the domain and data gathering from our user testing, we will produce different types of prototypes and test them. Since our prototype will not have fully functional, there will have the opportunity to further develop and refine the project. 
  * On the other hand, we still run the risk of having the concept fail because this project needs to keep the balance of the positive/negative effects of the users. Thus we need to process more user testing to prevent it, then we will have the opportunity to improve our evaluation skills.

<br>Reponses:<br>
* Because our project will be a human-centred design, the data gathering from the testers of the concept may not as expected by our team. Also, testers may not appreciate using a concept without fully functional to do the tasks they want to do. Thus we need to fully explain the test protocol of user testing. Also, the testers might find our concept does not suit their specific needs because of not fully functional and will not use it at all.

# 7.0 Reference
[1]
<br>Lorraine E. Maxwell and Suzanne L. Schechtman, “The Role of Objective and Perceived School Building Quality in Student Academic Outcomes and Self-Perception,” Children, Youth and Environments, vol. 22, no. 1, pp. 23–51, 2012. Available: https://www.jstor.org/stable/pdf/10.7721/chilyoutenvi.22.1.0023.pdf?refreqid=excelsior%3A481e373aedd612fad1213bc4c2115531&seq=1#page_scan_tab_contents
<br><br>[2]
<br>U. Gneezy, S. Meier, and P. Rey-Biel, “When and Why Incentives (Don’t) Work to Modify Behavior,” Journal of Economic Perspectives, vol. 25, no. 4, pp. 191–210, Nov. 2011. Available: https://pubs.aeaweb.org/doi/pdfplus/10.1257/jep.25.4.191
<br><br>[3]
<br>“Disruptive Behaviour in Religious and Secular High Schools: Teachers’ and Students’ Attitudes - Shlomo Romi, 2004.” [Online]. Available: https://journals.sagepub.com/doi/pdf/10.7227/RIE.71.8?casa_token=h9tKVzj8npcAAAAA%3AIa08MugSG7BKcXF7mY-riBm8Nj8mdzuM0RakYqlCCkg2-34E6juftDPySgPyByyEgWcKxxVExL33nw&. [Accessed: 06-Sep-2019].
<br><br>[4]
<br>“Lateness to meetings: Examination of an unexplored temporal phenomenon: European Journal of Work and Organizational Psychology: Vol 23, No 3.” [Online]. Available: https://www.tandfonline.com/doi/full/10.1080/1359432X.2012.745988. [Accessed: 06-Sep-2019].
<br><br>[5]
<br>“Late Attendance Research,” Google Docs. [Online]. Available: https://docs.google.com/document/d/1kEsGOi8hECtPF2uvR16I6uwh7df-P50Nh1XGHHKiGoM/edit?usp=embed_facebook. [Accessed: 06-Sep-2019].
<br><br>[6]
<br>I. Simeon, “Efficacy of Token Economy -Technique in Reducing Lateness Behaviour among Primary School Pupils in Kaduna Metopolis, Nigeria,” Journal of Sociology, vol. 7, p. 12, 2015. Available: https://www.icidr.org/jspap-vol7-no3-dec2015/Efficacy%20of%20Token%20Economy-Technique%20on%20Reducing%20Lateness%20Behaviour%20among%20Primary%20School%20Pupils%20in%20Kaduna%20Metropolis-Kaduna%20State-Nigeria.pdf
<br><br>[7]
<br>B. Gardner and A. L. Rebar, “Habit Formation and Behavior Change,” Oxford Research Encyclopedia of Psychology, Apr. 2019. Available:
https://oxfordre.com/psychology/view/10.1093/acrefore/9780190236557.001.0001/acrefore-9780190236557-e-129
<br><br>[8]
<br>Cao, J. (2019). “How To Change User Habits With Interaction Design,” [online] The Next Web. Available at: https://thenextweb.com/dd/2015/03/11/how-to-change-user-habits-with-interaction-design/
<br><br>[9]
<br>Adler, S., & Golan, J. (1981). “Lateness as a withdrawal behavior,” Journal of Applied Psychology, vol.66, No 5, pp.544-554, [online] The Next Web. Available at: 
http://dx.doi.org/10.1037/0021-9010.66.5.544
<br><br>[10]
<br>Morgan, N. and Ellis, G. (2019). “A Kit Bag for Promoting Positive Behaviour in the Classroom,” [online] Google Books. Available at: https://books.google.com.au/books?hl=en&lr=&id=GGcSBQAAQBAJ&oi=fnd&pg=PA3&dq=lateness+behaviour&ots=lVJ4Sui_Sh&sig=oONOK4rYAppxlYsH82a76pDooRo&redir_esc=y#v=onepage&q=lateness%20behaviour&f=false
