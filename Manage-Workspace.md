**WORK IN PROGRESS**

**Add local model to Workspace**
The easiest way to enable collaboration work on an existing or newly created model is:
- Create a new Git repository on your Git server (can be any cloud or on premise solution like [GitHub](https://github.com), [BitBucket](https://bitbucket.org), [GitLab](https://about.gitlab.com)...).
- Open (or create) your model.
- Open Collaboration menu and select "Add local model to workspace and publish"

![publishfirst](https://user-images.githubusercontent.com/5757396/44410026-d04f3f80-a563-11e8-9c1b-36e881d4749b.png)

- In the dialog that will appear, enter the URL of the newly created Git repository and your credentials on the Git server of your choice.
  > Don't confuse the URL of the web page with the URL of the Git repository (which usually ends with `.git`)!
- The model will be added to the Collaboration Workspace and publish on the Git server

**Import a model**. This action guides the user in importing a model contained in the model repository. The user will be guided and will have to enter the URL to access the model as well as the username and password. The model is then imported and opened. Technically this action creates a local clone of the remote git repository containing the model.

**Delete a model**. This action deletes the local copy of a remote model and removes it from the list of models. Remote model is not impacted.