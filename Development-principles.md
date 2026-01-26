## Git Branching strategy
We are using a slightly modified version of Gitflow as a branching model. A detailed introduction to Gitflow can be found [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

#### Main branch
The _main_ branch stores the official release history. The current version of the _main_ branch always stores the latest release.

#### Development branch
The _development_ branch serves as the integration branch for new feature and bugfix branches. It reflects the latest stable changes in the current development cycle.

#### Feature branches
Each new feature is implemented in a separate _feature_ branch. Feature branches use _development_ as their parent branch. When a feature is completed the respective branch gets merged back into development. 

A feature branch is created the following way:
````
git checkout development
git checkout -b feature/newfeature
````

#### Release branches
Once the _development_ branch has acquired enough features and bugfixes for a release, a release candidate branch is created based on the current version of the _development_ branch. For details on the release procedure please refer to the [release procedure](https://github.com/Dash-Industry-Forum/DASH-IF-Conformance/wiki/Release-Procedure) documentation.

The release candidate always includes a version number and is created in the following way:

````
git checkout development
git checkout -b RC-1.2.0
````

Once a release candidate is approved the respective branch is merged into the _main_ branch.

#### Bugfix branches
Similar to _feature_ branches, the _bugfix_ branches are created directly from _development_. In contrast to hotfixes, bugfixes are not considered criticial and do not require a fast new release. _Bugfix_ branches are created the following way:

````
git checkout development
git checkout -b bugfix/newbugfix
````

#### Hotfix branches
_Hotfix_ branches are used to quickly patch production releases in case of critical errors. _Hotfix_ branches are created directly from _main_ and merged back into _main_ and _development_ as soon as they are completed. Once the hotfix is applied a new release shall be created.

````
git checkout main
git checkout -b hotfix/newhotfix
````

## Pull requests
Once a feature or a hotfix branch is completed a new pull request against the _development_ (in case of _feature_ branches) or the _main_ branch (in case of _hotfix_ branches) is created:

1.  Navigate to the list of available branches. Depending on the concrete setup the new branch is available directly on the main repository or on your fork of the main repository.

<img width="1233" alt="Bildschirmfoto 2022-03-22 um 14 30 29" src="https://user-images.githubusercontent.com/2427039/159494521-b5566dfc-0809-48a8-bc0e-071a69ec29ce.png">

2. Click on "New pull request"
<img width="1345" alt="Bildschirmfoto 2022-03-22 um 14 38 22" src="https://user-images.githubusercontent.com/2427039/159494412-57e45c2a-2e5d-4cb4-bb8c-dc45d14b82b6.png">

3. Select the target (base) branch:
   * For feature branches select the _development_ branch
   * For hotfix branches select the _main_ branch
4. Provide a summary of your changes in the textfield
5. Click on "Create pull request"


## Github Actions
We have several Github actions in place to handle various tasks of our CI/CD chain:

### Automatic deployment
Once the `development`branch or the `master` branch are updated, a new version of the DASH-IF Conformance Software is automatically deployed on our server. We are using different URLs to map to the different branches of the Conformance Software:

* https://conformance.dashif.org/  
  * The latest official release of the application.
* https://staging.conformance.dashif.org/  
  * The state of the current 'development' branch. May contain bugfixes, features and progress that is not yet featured in a full release.

The scripts that trigger the deployment can be found in the `.github/workflows` folder of the project

### Linting
Changes to the `development` branch are automatically validated in terms of the code quality. This includes both static analysis of the code with [PHPStan](https://phpstan.org/) and linting with [PHP CodeSniffer](https://github.com/PHPCSStandards/PHP_CodeSniffer/).

These tools are installed by compsoer along with the depencies (see Installation Instructions), and can be run locally using:

- PHPStan: `./vendor/bin/phpstan analyse` 
  - **Note** This may need the extra `--memory-limit` option to increase available memory for analysis.
- PHPCodeSniffer: `./vendor/bin/phpcs ./app`
  - Some issues can be fixed by using the `phpcbf` counterpart: `./vendor/bin/phpcbf ./app`


### API documentation
Changes to the `development`branch trigger a workflow to update the Doxygen documentation. Internally, the Doxygen workflow pushes the latest changes of the documentation to the `gh-pages` branch of the project. Github uses the files located in this branch as the input for the hosted version of the documentation that can be found at http://dashif.org/DASH-IF-Conformance/.
