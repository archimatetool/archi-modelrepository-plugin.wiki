**WORK IN PROGRESS**

### Add local model to Workspace
The easiest way to enable collaboration work on an existing or newly created model is:
1. Create a new Git repository on your Git server (can be any cloud or on premise solution like [GitHub](https://github.com), [BitBucket](https://bitbucket.org), [GitLab](https://about.gitlab.com)...).
1. Open (or create) your model in Archi.
1. Select the "Collaboration > Add local model to workspace and publish" menu option:

   ![publishfirst](https://user-images.githubusercontent.com/5757396/44410026-d04f3f80-a563-11e8-9c1b-36e881d4749b.png)

1. In the dialog that will appear, enter the URL of the newly created Git repository and your credentials on the Git server of your choice.
   > Don't confuse the URL of the web page with the URL of the Git repository (which usually ends with `.git`)!
1. The model will be added to the Collaboration Workspace and published on the Git server

### Import a model
Once a model has been switched to collaborative mode and published on the server, it can be imported by another user:
1. Select the "Collaboration > Import Remote Model to Workspace" menu option:

   ![import-to-workspace](https://user-images.githubusercontent.com/5757396/48580099-8c7b9480-e91e-11e8-8204-c9ecc4257808.png)

1. In the dialog box that will appear, enter the Git repository’s URL and your credentials on the Git server.
1. The model will be added to the Collaboration Workspace.

### Delete a model
When you no longer wish to work on a model, you can remove it from your workspace through the "Collaboration > Delete Model from Workspace” menu action. You’ll then be prompted to confirm.
> This action only deletes your local copy. The remote model stored on the Git server will not be impacted.