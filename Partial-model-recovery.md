In some occasions, it might be handy to recover some views from a previous version of a model or a local copy made while solving an incident. This is an easy operation that can be done using the model merge feature of Archi and a jArchi script:

If you want to recover from a local backup of the model, open it. If you want to recover from a previous version, go to the _Change History_ tab (if you can't see it, open it using the _Collaboration > Toggle Change History_ menu), then right clic on the version you want to recover from, and select _Extract model from this commit_.

![coarchi-extract-model](https://github.com/archimatetool/archi-modelrepository-plugin/assets/5757396/56e9ef99-6f7f-4121-ac36-002fb22afabe)

> [!TIP]
> Once done, to avoid any mistake, it is recommended to rename the model so that it is explicit that it is the _backup_ model.

In this model, move all the views that you want to recover at the top-level _Views_ folder. Then delete all the other views and folders.

Now that your _Backup_ model only contains the needed views, right clic on the model name, then (from the contextual menu) run the script _Delete unused elements and relationships_. As its name implies, this script will remove all elements and relationships, except those used in the remaining views (this script can be found [here](https://gist.github.com/jbsarrodie/aae4ed4981ada94834cfdf48d978a13f)). Don't forget to save the model after the script has run.

![jarchi-delete-unused](https://github.com/archimatetool/archi-modelrepository-plugin/assets/5757396/39d0051e-902e-4369-8da1-c37bc22f1052)

The next step is to import this model into the target:
1. Make sur the target model is opened and selected in the model tree
2. Go to the menu and select _File > Import > Another Model Into Selected Model..._
   ![archi-model-merge](https://github.com/archimatetool/archi-modelrepository-plugin/assets/5757396/460a73a9-20d6-4ad6-a7bb-3588101113c5)
3. Clic on the _Choose..._ button and select your _Backup_ model
4. Make sure _Update existing objects and folders_ and _Show Status Dialog after importing_ are selected
5. Make sure _Update model information and top-level folders_ is **not** selected
6. Clic on the _Import_ button

In the status dialog window that will be shown after the import, you should see only informations. If you see some warnings, an in depth review of the model will be needed. So, in this case, copy the messages into the clipboard and then in a text editor so you have them available after having closed the dialog window.

The last step is the review phase: open the views which have be recovered and check they are fine. They should be easy to find as they will have been moved at the top-level _Views_ folder. If you had any warning, check each of them to decide whether or not the recovery was successful. When done, you can move the views back into the right folders, and then save the model.

> [!NOTE]
> If the model was managed using the collaboration plugin, don't forget to publish this new version using an explicit commit message.