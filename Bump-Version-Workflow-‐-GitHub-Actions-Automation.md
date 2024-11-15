This page describes the Bump Version Workflow implemented for the tudat repository to automate the process of bumping the dev version number and creating new dev release of the tudat conda package. 

### Overview

The workflow is a GitHub Action that triggers nightly at 01:00 CET. It checks for any new recent commits on the develop branch of the tudat repository and automatically handle version bumping if new commits are detected.

### Key Features

* Scheduled Trigger: Runs automatically at a defined time each day.
* Commit Monitoring: Detects if there are new commits in the develop branch within the last 24 hours.
* Automated Version Bump: Updates the version in the project files based on semantic versioning.
* Tag Creation: Creates a new Git tag corresponding to the bumped version.
* Push Updates: Pushes the version bump commit and tag to the develop branch.

### Workflow Details

1. Trigger Condition

The workflow is scheduled to run nightly at a specific time (e.g., midnight). It first checks for new commits on the develop branch within the last 24 hours using Git commands. If no new commits are found, the workflow terminates.

2. Version Bump

If new commits are detected:

 * The workflow determines the type of version bump needed (e.g., patch, minor, or major). For simplicity, this implementation assumes a patch bump unless otherwise specified.
 * The version number in the appropriate file (e.g., version.txt or package.json) is incremented.

3. Tag Creation

The workflow:

 * Creates a new Git tag matching the bumped version number (e.g., v1.2.3).
 * Associates the tag with the latest commit on the develop branch.

4. Push Updates

Both the version bump commit and the new tag are pushed back to the develop branch of the Tudat repository.

5. Integration with Tudat-Feedstock

This automated tagging process ensures that the Tudat-Feedstock repository detects the new version and triggers its Azure pipelines to build the updated Conda package.


### Workflow Execution

1. Detection: The workflow detects new commits on the develop branch.
2. Version Update: The version file is updated, committed, and tagged.
3. Push Changes: The updated version and tag are pushed to the Tudat repository.


