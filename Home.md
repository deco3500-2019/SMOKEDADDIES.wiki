
# Overview
# 1. Poster & Brochure
The poster and the brochure were used as the introductions at the showcase. These 2 materials showed with textures and visualisation, which makes audiences clearly understand our product and easier to get started. The poster and brochure included our product concept, problem space, how it works and development process. We maintained the consistency and aesthetics as we can for the designs of the poster and brochure. In the designs of the icons, we drew the main features of the product into the icons and with the text description to describe what the product is and how the entire product works.

## 1.1 Poster
![poster2](https://user-images.githubusercontent.com/54055843/67628726-4cef5380-f8b6-11e9-91d6-9a056ad02b2d.png)

## 1.2 Brochure
![brochure](https://user-images.githubusercontent.com/54055843/67630410-d280fc80-f8d2-11e9-87ec-2377cdabeb6c.png)

***

# 2. Prototype
There are two main prototypes for this product. One early prototype and the other is the perfection of the early prototype. The FIRST prototype was proven by Python code. To demonstrate the functionalities of this product and the initial prototype of how to interact with users. The second prototype is the prototype of Slackbot. The main purpose of the second prototype is to tell the user how to implement our concept and design in Slackbot through the form Slack, which is a mobile and social platform that is often used in class. So, it is great to show our thoughts.

Access the first Prototype from [First Prototype](https://github.com/deco3500-2019/SMOKEDADDIES/tree/master/prototype)

Access the Second Prototype **@latebet** in the slack and check the coding stuff from https://glitch.com/edit/#!/frill-myrtle

***

# 3. How To Use It
The entire use of the application has three main phases. The order is shown in the three
icons below. 

![how to use it](https://user-images.githubusercontent.com/54055843/67639011-954e5600-f936-11e9-856c-d35e5b4702b6.png)

- The first phase is the __“Declaring”__, @ the slack bot who are the potential latecomers of this class session. 

- The second phase __“Betting”__ is to declare the number of points you want to bet on those latecomers and put that into the pool. These 2 phases will start more than an hour before class. 

- The final phase is the __“Dividing”__, points from the pool will be divided to participants based on the results of the bet. The number of points of the loser will be assigned to the winner. The betting results and the points dividing will be raised at the start of the class.

- To  __Declare__ one must say "Hello" to the slack bot like so: '@latebet Hello'. Doing so the bot will respond to the user informing them of the bot as well as giving the user who said hello 100 points. When informing the user, the bot gives the bot three commands to choose from, '@latebet show points', '@latebet place bet' and '@latebet show points'. These commands allow the user to see more information on how to place a bet, how to view their points and how to see current bets that have taken place. 

 - To __Bet__, after the user had said hello, the user is able to '@latebet place bet', by doing so the user is given more information on how to bet. Theey're able to bet using two different methods. The easier method which is for first time betters or the quick bet. To bet type '@latebet bet that (user) will be (early/on-time/late) to (Course) (Class No.), I bet (points) points. This is the suggested betting command that is given to users. The other method is '@latebet quick bet (user who will be arriving) (early/on-time/late) (Course) (Class No.) (points willing to bet). This other betting method is for the more experienced in which want to make quick bets. Although if any user has bet on someone coming into class, the bot will promt the user with a message saying that they cannot bet on this person due to someone else betting on them. This was done that multiple people cound't bet on the same user and steal all their points. Lastly the better will be stopped if they try to spend more points then they have, this encourages users to bet wisely.

- After betting the user is then able to see all bets placed from every user ('@latebet show bets') as well as check how many points they have left after betting ('@latebet show points). 

- The __Dividing__ of points was not yet implemented into the system, however the proccess would of incorporated the system using location base system to 'check' into class. Then the points bet on the user would go to whoever bet correctly or arrived opposite to what was bet on them.

- Another unimplemented feature was the stopping of bets. This would of used the bot to not register any bets within the one hour before class starts. This is due to the fact that users being bet of would not have enough time to make it to class and hence might even encourage them to not turn up at all as they know they have no chance of making it in time. hence if someone was bet one or more hours prior to class then the person being bet on could change that.


***

# 4. Summary
## 4.1 Concept Description
Latebet is a Slackbot that aims to solve the current issue surrounding students behaviour in tardiness. We, Smokedaddies, want to reduce and reinforce this unwanted behaviour through this fun way. Users may bet on their peers in hopes that betting encourages their peer to come to class on time. In hopes that students are determined to prove others wrong, this  Slackbot helps in enforcing users into coming to class on time. Gradually this should increase the user’s tardiness in coming to class on time. The point system is an additional feature that encourages users to bet so that there is a reward system for betting correctly.

## 4.2 Problem Space
The focuses are on human behaviour, though more specifically tardiness in university students. Throughout the research, it has been found that this is a prevalent issue, one that is very detrimental to students that allow themselves to be affected by this. Studies have shown that if a person is aware that they are late the chance of an unexplained absence is greater than an explained absence which means that there is a lack of incentive to attend for that day once late. This paper went on, however, to explain that stimulation within the workplace had a direct correlation to lateness, where highly engaging environments boast lesser numbers of late employees. The method to do this is with an abstract incentive (to be described within the Design Opportunity section), hence changing the behaviour of all the tardy students.

## 4.3 Design Process
![desin process](https://user-images.githubusercontent.com/54055843/67639038-d8a8c480-f936-11e9-9fc7-21d797754c2d.png)

The initial idea came from a group brainstorming session on how we could better the lives of students throughout university. The original idea was focuded towards a healthy lifestyle but shifted to correcting behaviour after SMOKEDADDIES became more intrigued in the idea of helping people become a better person. 

After our group decided on fixing peoples behaviour in timemanagement and it's relation on correcting someones latness behaviour, we started to do the research under this concept domain. The researchcan be found in [Background Research](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Background-Research)

After some research was conducted a proposal was created in which we converted all the inromation gathered form the research into a document. We mainly introduced the research results for this problem domain of lateness behaviour, the design opportunities, plan in future and the team advantages. The summarised information is shown in the[Proposal](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Proposal)

Further research was conducted in which we turned to potential users and interviewed them to gather more information on how we could create a system and if they would use the system. We created the first interview questions based of areas of the studies that was not covered in the fomral research. These questions would help us in identifying a system in which we could create that could help in correcting behaviour. These questions and raw data from the interviews can be found here in [result of the first interview](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Interview-Reults). We also conducted an online survey for out project. The online survey  raw data is shown [here](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Result-of-Online-Survey).

The analysis of both the first interview and and survey can be found here. This analysis helped us in creating both the first and second prototype for our system. This analysis is found [here](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Testing-Analysis-and-User-Testing)

Base on the first interview result, we designed the first prototype. Access the [First Prototype](https://github.com/deco3500-2019/SMOKEDADDIES/tree/master/prototype).


Finally we tested the first prototype, we invited people to test our prototype by following the [scenario script](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Scenario-Script-For-Testing). We had a group member pretend to be the bot and a user use the system like the bot would. By doing so we were able to simulate the enviornment that a user would be in when using the system, in doing so we were able toget valuable feedback. We processed testing during the week 12 workshop and processed an interview after they using it. The raw data of the interview can be accessed [here](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Interview-for-Latebet-Second-Prototype). The analysis can be found [here](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/User-Testing-Analysis).

From the user testing, we processed the TAM Testing after the interview, the result can be accessed [here](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Result-of-TAM-Testing). And [Here](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Cognitive-Walkthrough-and-User-Evaluation) is the Cognitive Walkthrough and the User Evaluation.

After certain issues with the first prototype we moved the system to glitch in which we could use this system to easily create a slack bot. After some time the current prototype was made and was presented during the Week 13 demonstration. The code for the prototype can be found [here](https://glitch.com/edit/#!/frill-myrtle). To see the bot in action, add the slackbot called latebet into the channel and say '@latebet Hello'.

***

# Resources

1. A case study by Gneezy and Rustichini (2006) started charging parents in a daycare centre 10 shekels for picking up their children late, they found that late pickups had increased and the offending group was more likely to be late than the control group.
https://rady.ucsd.edu/faculty/directory/gneezy/pub/docs/fine.pdf


2. A study by Maxwell and Schechtman (2012) found that lateness “had no significant effect” on school building quality on students.
https://www.jstor.org/stable/pdf/10.7721/chilyoutenvi.22.1.0023.pdf?refreqid=excelsior%3A481e373aedd612fad1213bc4c2115531&seq=1#page_scan_tab_contents

3. A study by Romy found that students perceive serious offences and absences/lateness more severely than their teachers. Teachers perceived eating/drinking in class, disrupting the class, and non-participation more severely than students. 
https://doi.org/10.7227/RIE.71.8

4. Another study found that meeting lateness had “potentially important implications for individuals, meetings, relationships, groups, and the organization”.
https://www.tandfonline.com/doi/full/10.1080/1359432X.2012.745988

5. A study in Nigeria employed a token reward system, and found that the token economy can be effectively used to reduce lateness behaviour in pupils. 
https://www.icidr.org/jspap-vol7-no3-dec2015/Efficacy%20of%20Token%20Economy-Technique%20on%20Reducing%20Lateness%20Behaviour%20among%20Primary%20School%20Pupils%20in%20Kaduna%20Metropolis-Kaduna%20State-Nigeria.pdf

6. Found a school teacher's guide to reducing lateness, addresses the issue with the concern of the wellbeing of the students.
https://books.google.com.au/book?shl=en&lr=&id=GGcSBQAAQBAJ&oi=fnd&pg=PA3&dq=lateness+behaviour&ots=lVJ4Sui_Sh&sig=oONOK4rYAppxlYsH82a76pDooRo&redir_esc=y#v=onepage&q=lateness%20behaviour&f=false.

7. A research pointed out minor penalties could not reduce the lateness.
https://pubs.aeaweb.org/doi/pdfplus/10.1257/jep.25.4.191

8. A research said the reward system like the token economy could reduce the people lateness.
https://journals.sagepub.com/doi/pdf/10.7227/RIE.71.8?casa_token=h9tKVzj8npcAAAAA%3AIa08MugSG7BKcXF7mY-riBm8Nj8mdzuM0RakYqlCCkg2-34E6juftDPySgPyByyEgWcKxxVExL33nw&

9. A research showed the reward system like the wellbeing could reduce the people lateness.
https://books.google.com.au/books?hl=en&lr=&id=GGcSBQAAQBAJ&oi=fnd&pg=PA3&dq=lateness+behaviour&ots=lVJ4Sui_Sh&sig=oONOK4rYAppxlYsH82a76pDooRo&redir_esc=y#v=onepage&q=lateness%20behaviour&f=false

10. Habit Formation and Behavior Change
https://oxfordre.com/psychology/view/10.1093/acrefore/9780190236557.001.0001/acrefore-9780190236557-e-129

11. There is an article mentioned the main way to create a habit involves three steps, and good feedback and rewards strengthen this new habit.
https://thenextweb.com/dd/2015/03/11/how-to-change-user-habits-with-interaction-design/
![Figure](https://user-images.githubusercontent.com/33112883/64347045-96e65680-d036-11e9-9940-b31e18009fa7.png)







