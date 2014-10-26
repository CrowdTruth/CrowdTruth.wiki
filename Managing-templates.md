## Template Library

All the available templates are stored in the _Template Library_. Each template type, apart the actual template, has information about its format (text, image, video) and the version, initially equal to 0. When you overwrite a template, the number representing the version is increased.

You can provide a template to a job in two ways:
- In our system you can use a template that already exists in the Template Library
- You can create own template on the platform and download the template (by refreshing the job)

## Managing templates
At each job there are two buttons: _load_ and _save_ template (remember: you cannot load a template to a running/finished job).

* _load_: you can choose a template that you want to assign to this particular job.
* _save_: you can save the template that is at your current job in our system. For example, if you fixed a bug, or did a modification to the original template. Below we present the form appearing when you click the save button:

<p align="center">
<img src="https://github.com/CrowdTruth/CrowdTruth/blob/dev/public/images/jobsbeta_savetemplate.png" />
</p>

If the template is named _MyTem_, and you modified the template on the platform, you should save the changes (remember to refresh the job firstly!). In this case you might give a new name: you can enter any name, probably containing the name of the base template plus the modification, for example _MyTemModified_. If you just fixed a bug, then you might want to keep the current template type _MyTem_. In this case the template is overwritten and has a newer version.

The check-box allows you to choose if the current job should be based on the newly created template or should keep its current one.
