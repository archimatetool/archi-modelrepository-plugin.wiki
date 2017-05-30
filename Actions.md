Here is the list of things a user can do:

**Import a model**. This action guides the user in importing a model contained in the model repository. The user will be guided and will have to enter the URL to access the model as well as the username and password. The model is then imported and opened. Technically this action creates a local clone of the remote git repository containing the model.

**Delete a model**. This action deletes the local copy of a remote model and removes it from the list of models. Remote model is not impacted.

**Refresh a model**. This action updates the local copy of model by importing and merging all changes that have been published to the remote model by other users.

**Abort changes**. This action allows the user to undo any locally made but unpublished changes. An update is provided if changes have been made by other users to the model repository. Technically the update is a "git reset".

**Open a model**. This action allows the user to open a previously imported model. An update is provided if changes have been made by other users to the model repository. Technically the update is a "git pull".

**Save changes**. This action is the usual "Save" provided by Archi. Changes are saved but no commits are created.

**Commit changes**. This action locally backs up the changes without publishing them. The user will have to enter a message describing their changes. Technically this corresponds to the creation of a local commit.

**Publish a model**. This action allows the user to share his changes with his colleagues by saving them to the (remote) model repository. If necessary, a resolution of conflicts can be triggered. Technically the publication corresponds to a "git pull" followed by a "git push".