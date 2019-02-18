_This page is intended as a was to discuss and collaborate about the main feature developped during 2018-Sprint#3_

## Overall Sprint goal
The main goal of this sprint is to add support for merging external model (stored in a single file) into a model already imported in the collaboration workspace. This will support several use-cases such as:
- Share a model with someone who doesn't use collaboration plugin and import it back at a later time (while being able to create a commit with those "offline" changes)
- Import an architecture reference model (having its own lifecycle) into a model while still allowing later updates
- Import some generated architecture model (from a CMDB, an inventory tool, some code-to-model solution...) into a model while still allowing later updates

## Conventions
In the following, I'll use the following conventions:
- **main-model** refers to the model which is already in collaboration mode and has been imported in a collaboration workspace
- **external-model** will refer to the model stored in a `.archimate` file that we'll import into the **main-model**
- **orphan-branch** refers to the collaboration branch which has been created as _orphan_ (in [git terminology](https://csinaction.com/2016/02/12/orphaned-brachnes-in-git/))