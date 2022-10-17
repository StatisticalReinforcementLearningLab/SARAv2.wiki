Last updated on October 16 2022

## Introduction
SARA v2 code is divided into two parts: (1) [phone code](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code) and (2) [server side code](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/server_side_codes). As the name implies, the phone code is for the phone. The phone code is largely written in [ionic 5](https://ionicframework.com/docs/v5)--a cross-platform language that is deployable on Android and iPhones without extensive platform-specific changes. The server-side code is written in python. The server-side code is broadly categorized into two categories: (i) micro-services written in [flask](https://flask.palletsprojects.com/en/2.2.x/) and [docker](https://www.docker.com/), which act as API endpoints for the phone app to grab information from the server (ii) [cron jobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) that periodically run tasks, for example parsing survey data. 

#### **Current limitations**

1. Both server-side and phone codes were initially written to maximize modularity. Maximum modularity is a core principle for large code bases. However, the modules must interact at some point, and some states of the app must be managed (especially on the phone code). We are yet to converge on a good plan for micro-service communication and state management. 
2. The code has to be commented, and we need better test coverage to protect against accidental code changes.

#### **Latest code**
- **Oct 16, 2022**: Latest version of the code is at [main](https://github.com/StatisticalReinforcementLearningLab/SARAv2)
- **May 28, 2020**: Latest version of the CHOP deployment of the code is at [AdaptsBranchV3](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3)


## Modules
### Phone code modules
The [phone code](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code) uses angular modules, components and services to modularize the code. The data upload functionality is currently supported for AWS S3 and HTTP post messages to flask endpoints.

- [Survey module](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/survey): 
The goal of this module is to create a survey. A step-by-step guide to creating a survey is linked [here](https://github.com/StatisticalReinforcementLearningLab/SARAv2/blob/master/phone_code/src/app/survey/README.md).
    - Example 1: [AYA survey for ADAPTS](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/survey/aya-sample-survey). This survey renders this [JSON-fromatteed question set](https://github.com/StatisticalReinforcementLearningLab/SARAv2/blob/master/phone_code/src/assets/data/alex_survey_aya.json) 
    - Example 2: [Caregiver survey for ADAPTS](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/survey/sample-survey)
    - [Dynamic survey](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/survey/dynamic-survey): This component renders a JSON file as a survey

- [Incentive module](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive) This module contains several sub-modules to create the aquariums, memes, altruistic messages, money, life-insights, etc. "Other pages" section aggregates the incentives presented.
    - [Levels](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/aquarium) (This code is built on [Phaser 2 game engine](https://phaser.io/examples/v2))
        - [FishBowl1](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/aquarium/levels/FishBowlL1), [FishBowl2](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/aquarium/levels/FishBowlL2)
        - [SeaLevelL3](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/aquarium/levels/SeaLevelL3), [SeaLevelL4](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/aquarium/levels/SeaLevelL4)
        - [TundraLevelL5](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/aquarium/levels/TundraLevelL5), [TundraLevelL51](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/aquarium/levels/TundraLevelL51)
        - [RainforestL6](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/aquarium/levels/RainforestL6)
    - [Money](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/award-money)
    - [Memes](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/award-memes)
    - [Altruistic message](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/award-altruism)
    - [Life-insights](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/life-insights): Needs work.
    - **Other pages**
        - [Info page](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/info-page) contains details how to earn incentives
        - **Collection pages**: The following views contain lists of unlocked reinforcements
            - [Unlocked memes](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/unlocked-memes)
            - [Unlocked altruistic messages](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/unlocked-altuistic-messages)
            - [Unlocked inspirational quotes](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/incentive/unlocked-inspirational-quotes)

- [User profile module](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/src/app/user) Handles user login and keeps user-specific information, e.g., points, unlocked memes, etc.
- [Notification codes](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/phone_code/copy_these_files) 


#### **Connection codes**
- Todo: add `ngrx` for state management. That should handle most of the connection issues. 

<br/><br/>
### Server-side codes
See the docs in the [readme](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/master/server_side_codes) to see how the different pieces of the server side codes.
#### Kubernates
- Todo: Use Kubernates to put all the micro-services together.

<br/><br/>
## Quick links:
- [How to run the phone app](https://github.com/StatisticalReinforcementLearningLab/SARAv2#how-to-run-this-code)