![.env file in agent root folder](https://github.com/Dinomite-Studios/unity-build-task/blob/master/Wiki/agent_setup_win_env_file.PNG)

![environment variable definition](https://github.com/Dinomite-Studios/unity-build-task/blob/master/Wiki/agent_setup_env_file_content.PNG)

Now that you have configured the agent's environment variables as needed for the Unity build task to work, you can start the agent. Open a Windows PowerShell window and navigate to the agent's root directory. Then type:

`.\run`

to run the agent. Open your Azure DevOps organization in a browser of your choice and in the `Organization settings` under `Agent pools` select your agent pool and find the right agent. Verify it's online and under capabilities verify it has the Unity editor folder location environment variable set.

![agent capabilities overview](https://github.com/Dinomite-Studios/unity-build-task/blob/master/Wiki/agent_setup_azure_capabilities.PNG)