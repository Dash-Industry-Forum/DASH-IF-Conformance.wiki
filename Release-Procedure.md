The release procedure is split up into two main parts, the "release candidate" and the official "release".

## Preparing a release candidate
Once the development branch has acquired enough features and bugfixes for a release, a release candidate branch is created based on the current version of the development branch. The release candidate should be tested over a 1-2 week timespan before doing the official release.

#### 1. Create a RC branch

The release candidate always includes a version number and is created in the following way:

````
git checkout develop
git checkout -b RC-1.2.0
git push origin RC-1.2.0
````

#### 2. Preparing the release notes
The release notes should include all the changes since the last official release. Each entry in the release notes should contain at least the following information:
* A link to the corresponding pull request or a specific commit 
* A short textual description of the change
* Categorization of the change

An example of release notes:
````text
DASH-IF Conformance software - Release candidate version X.X

Features
#1 Add first version of a new CLI that outputs the test results in JSON format

Improvements
#2 Improve the structure in module XY

Bugfixes
#3 Fix a bug in the Conformance Frontend that causes the UI to crash
````

#### 3. Announcing the release candidate
tbd, need to agree where we announce this