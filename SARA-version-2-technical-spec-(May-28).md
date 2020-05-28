SARA v2 is a modularized app which contains a number of different modules to complete a survey, provide incentives, and save data on the cloud. 


_One current limitation of SARA v2 is the modules are connected in an unthoughtful way; e.g., functions for providing incentives are directly called from the survey module. This is problematic since it merges the application-specific logic (e.g., how CHOP wants the surveys and incentives to be linked) with the SARA codebase itself.   _

**May 28**: the latest version is at [AdaptsBranchV3](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3)

## Modules
- [Survey module](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/survey): 
The goal of this module is to create a survey. A step-by-step guide to creating a survey is linked [here](https://github.com/StatisticalReinforcementLearningLab/SARAv2/blob/AdaptsBranchV3/src/app/survey/README.md).
    - Example 1: [AYA survey for ADAPTS](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/survey/aya-sample-survey)
    - Example 2: [Caregiver survey for ADAPTS](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/survey/sample-survey)
    - [Dynamic survey](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/survey/dynamic-survey): This component renders a JSON file as a survey

- [Incentive module](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/incentive)
- [User profile module](https://github.com/StatisticalReinforcementLearningLab/SARAv2/tree/AdaptsBranchV3/src/app/user)
- Notification codes (todo)


## **Connection codes**
- 