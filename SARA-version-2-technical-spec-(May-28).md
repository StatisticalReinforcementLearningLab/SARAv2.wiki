SARA v2 is a modularized app which contains a number of different modules to complete a survey, provide incentives, and save data on the cloud. 


_One current limitation of SARA v2 is that the modules are connected in an unthoughtful way; e.g., functions for providing incentives are directly called from the survey module. This is problematic since it merges the application-specific logic (e.g., how CHOP wants the surveys and incentives to be linked) with the SARA codebase itself._

**May 28**: the latest version of the code is at [AdaptsBranchV3](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3)

## Modules
- [Survey module](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/survey): 
The goal of this module is to create a survey. A step-by-step guide to creating a survey is linked [here](https://github.com/StatisticalReinforcementLearningLab/SARAv2/blob/AdaptsBranchV3/src/app/survey/README.md).
    - Example 1: [AYA survey for ADAPTS](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/survey/aya-sample-survey)
    - Example 2: [Caregiver survey for ADAPTS](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/survey/sample-survey)
    - [Dynamic survey](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/survey/dynamic-survey): This component renders a JSON file as a survey

- [Incentive module](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive)
    - [Levels](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/aquarium) (This code is built on [Phase 2](https://phaser.io/examples/v2))
        - [FishBowl1](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/aquarium/levels/FishBowlL1), [FishBowl2](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/aquarium/levels/FishBowlL2)
        - [SeaLevelL3](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/aquarium/levels/SeaLevelL3), [SeaLevelL4](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/aquarium/levels/SeaLevelL4)
        - [TundraLevelL5](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/aquarium/levels/TundraLevelL5), [TundraLevelL51](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/aquarium/levels/TundraLevelL51)
        - [RainforestL6](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/aquarium/levels/RainforestL6)
    - [Money](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/award-money)
    - [Memes](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/award-memes)
    - [Altruistic message](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/award-altruism)
    - [Life-insights](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/life-insights): Needs work.
    - **Other pages**
        - [Info page](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/info-page) contains details how to earn incentives
        - **Collection pages**: The following views contain lists of unlocked reinforcements
            - [Unlocked memes](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/unlocked-memes)
            - [Unlocked altruistic messages](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive/unlocked-altuistic-messages)
            - Unlocked inspirational quotes

- [User profile module](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/user)
- [User profile module](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/user)
- Notification codes (todo)


## **Connection codes**
- 


## Quick links:
- [How to run the app](https://github.com/StatisticalReinforcementLearningLab/SARAv2#how-to-run-this-code)
- 