Now that you have all the tools needed to built a KSP mod, you need to configure your environment to ensure all the pieces are together.  Follow the instructions below 

# Pull Project Template
A sample Visual Studio solution has been created in this repository under [Code](https://github.com/jrolstad/kerbalspaceprogram-mod-training).  We need to pull this source code down onto your machine to get started.
1. Open a new tab in your browser and navigate to this [repo](https://github.com/jrolstad/kerbalspaceprogram-mod-training)
2. Using [these instructions](https://help.github.com/en/desktop/contributing-to-projects/cloning-a-repository-from-github-to-github-desktop), clone the **kerbalspaceprogram-mod-training** repo to your machine
3. When the repo is pulled down, ensure it is functional by opening the **src/ksp-mod-training.sln** file in Visual Studio.

# Build in Visual Studio
1. After you have successfully opened the Visual Studio solution, ensure that the projects are build-able by right clicking on the solution and selecting **Build**.  It should build successfully without errors.
2. If there are errors, you may need to update the location for KSP binaries on your machine.  They should be located in the following locations:
    * KSP_INSTALL_FOLDER\KSP_Data\Managed\Assembly-CSharp.dll
    * KSP_INSTALL_FOLDER\KSP_Data\Managed\UnityEngine.dll
    * KSP_INSTALL_FOLDER\KSP_Data\Managed\UnityEngine.CoreModule.dll 
3. Once the binaries are updated, all projects should be buildable.  We're now ready to create our first module!