If someone forgot to schedule a [[planned maintenance window]] to do some impacting changes on the model (such as merging concepts, or moving objects, folders or views), or if someone forgot to publish his/her own changes before a planed maintenance window, then several conflicts can be raised. In this context, whatever the action taken (keeping _mine_ or _theirs_), a message saying that _"File is not directory or folder.xml does not exist."_ can appear, leading to a corrupted model (the underlying reason is documented [here](https://github.com/archimatetool/archi-modelrepository-plugin/issues/130)).

When this happens, the only option is to delete the local model from the workspace, and then import the remote model back in.

> [!WARNING]
> Obviously, doing so will lead to all your local (non published) changes to be lost. If you don't want this to happen, then create a local copy of the model before (using the _File > Save As..._ menu), and do a [[partial model recovery]] after.