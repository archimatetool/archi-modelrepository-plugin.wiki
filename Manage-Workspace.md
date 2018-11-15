**WORK IN PROGRESS**

### Add local model to Workspace
The easiest way to enable collaboration work on an existing or newly created model is:
- Create a new Git repository on your Git server (can be any cloud or on premise solution like [GitHub](https://github.com), [BitBucket](https://bitbucket.org), [GitLab](https://about.gitlab.com)...).
- Open (or create) your model.
- Open Collaboration menu and select "Add local model to workspace and publish"

![publishfirst](https://user-images.githubusercontent.com/5757396/44410026-d04f3f80-a563-11e8-9c1b-36e881d4749b.png)

- In the dialog that will appear, enter the URL of the newly created Git repository and your credentials on the Git server of your choice.
  > Don't confuse the URL of the web page with the URL of the Git repository (which usually ends with `.git`)!
- The model will be added to the Collaboration Workspace and publish on the Git server

### Import a model
This action guides the user in importing a model contained on a Git server.

>(should be translated from french) Une fois un modèle basculé en mode collaboratif et publié sur le serveur, il est possible de l’importer depuis un autre poste via le menu « Collaboration > Import Remote Model to Workspace » :

![import-to-workspace](https://user-images.githubusercontent.com/5757396/48580099-8c7b9480-e91e-11e8-8204-c9ecc4257808.png)

>(should be translated from french) Dans la boite de dialogue suivante, renseigner l’URL du dépôt Git, ainsi que le nom d’utilisateur sur le système de gestion de source et le mot de passe associé.

### Delete a model
This action deletes the local copy of a remote model and removes it from the list of models. Remote model is not impacted.