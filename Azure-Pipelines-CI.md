This is step-by-step guide on how to setup Azure Pipelines Continuous Integration for building Dplug-based plugins.

1. Add an `azure-pipelines.yml` to your repository. Commit and push. Follow the [template below](#creating-azure-pipelinesyml-file) to fill it.
2. Register Azure DevOps account [here](https://azure.microsoft.com/en-us/services/devops/).
3. Click `New project` in the Azure DevOps dashboard. Optionally make project public if you want people to access the builds.
5. Here is a good time to add `aeffect.h` and `aeffectx.h` as secure files. [See below](#uploading-aeffecth-and-aeffectxh-as-secure-files)..
6. Click `Pipelines` in the left panel and click `Create Pipeline`.
7. Select one the options for source repositery (such as `Github (YAML)` or `Bitbucket (YAML)` and fill the repositery information.
8. Press `Confirm password` and then `Approve and Install` to give Azure Pipelines access to your repository.
9. Click `Starter pipeline` to create new file in your repository. UI will prompt you to commit it to your repository as the last step. This will create and commit `azure-pipelines.yml` file in the root of the repository.
Alternatively select `Existing Azure Pipelines YAML file` and choose already committed file in your repository. This way you can choose the filename and path.
10. To access build artifacts click the build and the `Artifacts` column on the right
1. Press `Save and Run` to finish the setup.

# Creating azure-pipelines.yml file

You can take inspiration from the Dplug Azure configuration file:
https://github.com/AuburnSounds/Dplug/blob/master/azure-pipelines.yml


## Uploading `aeffect.h` and `aeffectx.h` as secure files

In order to build VST2 plugins you need to have `aeffect.h` and `aeffectx.h` headers in `VST2_SDK\pluginterfaces\vst2.x` directory during the build, with `VST2_SDK` environment variable pointing to directory containing `pluginterfaces` directory.

If your repository is private you may include those files directly in your repository. But for public repository you want to them to be hidden. For this you can use secure files feature:

1. Go to your project on Azure DevOps
1. Open `Pipelines`
1. Click `Library`
1. Click `Secure files`
1. Add `aeffect.h` and `aeffectx.h` files
1. In Pipeline permissions, check the "Authorize for use in all pipelines"
1. Uncomment `download of secure files` tasks in the `azure-pipelines.yml` file
1. On first run notification will pop up, you need to grant pipeline the access to secure files

# Extra links

* [List of available OSes](https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/hosted)
* [Secure files](https://docs.microsoft.com/en-us/azure/devops/pipelines/library/secure-files)
* [Variables](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/variables)
* [Publishing artifacts](https://docs.microsoft.com/en-us/azure/devops/pipelines/artifacts/pipeline-artifacts)
* [Build pipeline triggers](https://docs.microsoft.com/en-us/azure/devops/pipelines/build/triggers)

# D projects using Azure pipelines

* [LDC](https://github.com/ldc-developers/ldc)