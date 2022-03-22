## Git Branching strategy
We are using a Gitflow as a branching model. A detailed introduction to Gitflow can be found [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

#### Main branch
The main branch stores the official release history. 

#### Development branch
The development branch serves as the integration branch for new feature branches

#### Feature branches
Each new feature is implemented in a separate feature branch. Feature branches use _development_ as their parent branch. When a feature is completed the respective branch gets merged back into development. 

A feature branch is created the following way:
````
git checkout development
git checkout -b feature_branch
````


## Pull requests
Once a feature or a hotfix branch is completed a new pull request against the _development_ (in case of feature branches) or the _main_ branch (in case of hotfix branches) is created:

1.  Navigate to the list of available branches. Depending on the concrete setup the new branch is available directly on the main repository or on your fork of the main repository.

<img width="1233" alt="Bildschirmfoto 2022-03-22 um 14 30 29" src="https://user-images.githubusercontent.com/2427039/159494521-b5566dfc-0809-48a8-bc0e-071a69ec29ce.png">

2. Click on "New pull request"
<img width="1345" alt="Bildschirmfoto 2022-03-22 um 14 38 22" src="https://user-images.githubusercontent.com/2427039/159494412-57e45c2a-2e5d-4cb4-bb8c-dc45d14b82b6.png">

3. Select the target (base) branch:
   * For feature branches select the _development_ branch
   * For hotfix branches select the _main_ branch
4. Provide a summary of your changes in the textfield
5. Click on "Create pull request"


## Code linting
tbd
## Unit testing
tbd
## Functional testing
tbd
