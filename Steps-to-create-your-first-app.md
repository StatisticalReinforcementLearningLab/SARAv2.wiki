1. **Create a new branch for your app.** Follow this link to create a new branch: 
   `> https://guides.github.com/activities/hello-world/`



2. **Go to our repository page on github**: 
   > https://github.com/mashfiqui-rabbi/SARAv2. 

   Click on "Pull Request" button in the repo header following the reference on step 1 to pull our code in your own laptop or desktop; or you can github command or use sourcetree (https://www.sourcetreeapp.com/) to pull our code.

3. **Create a first page to display Aquarium**:

   Change home.page.html to below or you an create a new component, change .html file as below and change app-routing.module.ts to have first page show the new component:

   `<ion-content><app-demo-aquarium></app-demo-aquarium></ion-content>`

4. **create a button to call the dynamic survey**

   At demo-aquarium.component.html, add below to ion-toolbar

    `<ion-buttons slot="end"><ion-button href="/survey/dynamicsurvey">Start Survey</ion-button></ion-buttons>`

5. **How can you create your own survey**

   * create json file to put in folder /assets/data, refer to the format of alex_survey.json.
   * change fileLink in file survey/sample-survey.component.html to be the name of the json file created above 

