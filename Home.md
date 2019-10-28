
# Overview
# 1. Poster & Brochure
The poster and the brochure were used as the introductions at the showcase. These 2 materials showed with textures and visualisation, which makes audiences clearly understand our product and easier to get started. The poster and brochure included our product concept, problem space, how it works and development process. We maintained the consistency and aesthetics as we can for the designs of the poster and brochure. In the designs of the icons, we drew the main features of the product into the icons and with the text description to describe what the product is and how the entire product works.

## 1.1 Poster
![poster2](https://user-images.githubusercontent.com/54055843/67628726-4cef5380-f8b6-11e9-91d6-9a056ad02b2d.png)

## 1.2 Brochure
![brochure](https://user-images.githubusercontent.com/54055843/67630410-d280fc80-f8d2-11e9-87ec-2377cdabeb6c.png)

# 2. Prototype
There are two main prototypes for this product. One early prototype and the other is the perfection of the early prototype. The two prototypes are low-fidelity prototypes and high-fidelity prototypes. The low-fidelity prototype was proven by Python code. To demonstrate the functionalities of this product and the initial prototype of how to interact with users. The high-fidelity prototype is the prototype of Slackbot. The main purpose of the high-fidelity one is to tell the user how to implement our concept and design in Slackbot through the form Slack, which is a mobile and social platform that is often used in class. So, it is great to show our thoughts.

Access the Low-fidelity Prototype from [Low-fidelity Prototype](https://github.com/deco3500-2019/SMOKEDADDIES/tree/master/prototype)

Access the High-fidelity Prototype **@latebet** in the slack and check the coding stuff from https://glitch.com/edit/#!/frill-myrtle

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


# 4. Summary
## 4.1 Concept Description
Latebet is a Slackbot that aims to solve the current issue surrounding students behaviour in tardiness. We, Smokedaddies, want to reduce and reinforce this unwanted behaviour through this fun way. Users may bet on their peers in hopes that betting encourages their peer to come to class on time. In hopes that students are determined to prove others wrong, this  Slackbot helps in enforcing users into coming to class on time. Gradually this should increase the user’s tardiness in coming to class on time. The point system is an additional feature that encourages users to bet so that there is a reward system for betting correctly.

## 4.2 Problem Space
The focuses are on human behaviour, though more specifically tardiness in university students. Throughout the research, it has been found that this is a prevalent issue, one that is very detrimental to students that allow themselves to be affected by this. Studies have shown that if a person is aware that they are late the chance of an unexplained absence is greater than an explained absence which means that there is a lack of incentive to attend for that day once late. This paper went on, however, to explain that stimulation within the workplace had a direct correlation to lateness, where highly engaging environments boast lesser numbers of late employees. The method to do this is with an abstract incentive (to be described within the Design Opportunity section), hence changing the behaviour of all the tardy students.

## 4.3 Design Process
![desin process](https://user-images.githubusercontent.com/54055843/67639038-d8a8c480-f936-11e9-9fc7-21d797754c2d.png)
### 4.3.1 Idea Generation
We process the first interview of the idea generation, access the [result of the first interview](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Interview-Reults).

### 4.3.2 Feedback of the Project Idea
After we have the idea of the first prototype, we process the presentation about our concept. Access the [feedback of presentation](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Feedback-of-First-Presentation).

Then we process an online survey about our project idea. The result of online survey is showing [here](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Result-of-Online-Survey).

### 4.3.3 Background Research
After we have some initial concepts and ideas, we started to do the research under this concept domain. The researches and the founds showed in [Background Research](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Background-Research)

### 4.3.4 Proposal Phase
After the 3 steps shown above, we wrote the proposal at this phase. We mainly introduced the research results for this problem domain of lateness behaviour, the design opportunities, plan in future and the team advantages. The details showed in [Proposal](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Proposal)

### 4.3.5 Low-fidelity Prototype
Base on the first interview result, we designed the first low-fidelity prototype. Access the [Low Fidelity Prototype](https://github.com/deco3500-2019/SMOKEDADDIES/tree/master/prototype).

### 4.3.6 High-fidelity Prototype
After we finished the low-fidelity Prototype, we start to develop to the second prototype based on the feedback received. The High-fidelity Prototype can be accessed [here](https://glitch.com/edit/#!/frill-myrtle).

### 4.3.7 User Testing of High-fidelity Prototype
#### 4.3.7.a Interview
When we finished the high-fidelity prototype, we start to invite people to test our prototype by following the [scenario script](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Scenario-Script). We processed testing during the week 12 workshop and processed an interview after they using it. The results of the interview can be accessed [here](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Interview-for-Latebet-High-fidelity-Prototype).

#### 4.3.7.b TAM & SUS Testing
We processed the TAM & SUS Testing after the interview, the result can be accessed [here](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Result-of-TAM-&-SUS-Testing). [Here](https://github.com/deco3500-2019/SMOKEDADDIES/wiki/Cognitive-Walk-and-User-Evaluation) is the Cognitive Walkthrough and the User Evaluation






