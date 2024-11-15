This page describes the Bump Version Workflow implemented for the tudat repository to automate the process of bumping the dev version number and releasing a new tudat dev conda package. 


### Workflow execution sequence

1. **Trigger**: The workflow is triggered automatically at 01:00 AM CET every day. 

2. **Action**: After the workflow is triggered, tt checks for any new commits on the develop branch of the tudat repository in the last 24 hours. If there are new commits detected, the following actions are performed in order:
   1. Bump version in tudat: The dev version number in version and .bumpversion.cfg file is bumped, a tag is created, and a commit with that tag and the new version number is pushed to the tudat repository.
   2. Bump dev version in tudat-feedstock: The dev version number in meta.yml of tudat-feedstock is bumped, a commit and a tag is created and pushed to the tudat-feedstock repository. This commit on the develop branch of tudat-feedstock triggers the azure pipelines resulting in the creation of a tudat dev conda package with this version number. 


### Workflow implementation details

- The workflow is implemented as a GitHub action workflow. It runs automatically every day at a specified time (01:00 AM CET). 

-  The workflow lives in the master branch, but performs write actions on the develop branch. This is because GitHub requires scheduled GitHub action workflows to be implemented in the default branch. 

- **Personal Access Token**: Since the workflow makes commits to another repository (tudat-feedstock) in the tudat-team organization, it uses a Personal access token. This token can be found in ... 






