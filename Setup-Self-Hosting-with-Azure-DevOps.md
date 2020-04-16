# Windows
## Download
Make a directory called `vsts` (anywhere you want the agent located, but keep the path short).

Download the agent at https://vstsagentpackage.azureedge.net/agent/2.165.2/vsts-agent-win-x64-2.165.2.zip

Extract the archive inside `vsts`.

## Configuration
Inside `vsts`, run `.\config.cmd`. This will initiate the configuration process.

The organization/server URL is https://dev.azure.com/CBICA/

For authorization method, select **PAT** (default) and the token is `wje6v7sj5ntglbpsexgf3e4nuww2evrytf24wz6oe4btibdr5ijq`

The agent pool name is `Windows` (case sensitive)

Keep `_work` as default and machine name as default (or you can pick one you like, as long as the name has not existed)

## Running the agent
If you want to run the agent **as a service** (admin privilege needed), select **Yes** to all questions.

Else, choose **No** to all questions.

If you selected **No** and want to test if the agent works, run `.\run.cmd` to start an interactive session.

In both cases, for the agent to stay alive, the machine must be kept on running.

## Current agent
Agent `SBIA-PC132` is set up under **NgoPh** user account, running **interactively**. In case the machine is shut down or goes to sleep, the agent will stop running. To restart the agent, log into machine `SBIA-PC132`, find the agent inside user **NgoPh**, and rerun the agent using one of the methods described above.

# Linux
## Download
Make a directory called `vsts` (anywhere you want the agent located, but keep the path short).

Download the agent at https://vstsagentpackage.azureedge.net/agent/2.165.2/vsts-agent-linux-x64-2.165.2.tar.gz

Extract the archive inside `vsts`.

## Configuration
Inside `vsts`, run `./config.sh`. This will initiate the configuration process.

The organization/server URL is https://dev.azure.com/CBICA/

For authorization method, select **PAT** (default) and the token is `wje6v7sj5ntglbpsexgf3e4nuww2evrytf24wz6oe4btibdr5ijq`

The agent pool name is `Linux` (case sensitive)

Keep `_work` as default and machine name as default (or you can pick one you like, as long as the name has not existed)

## Running the agent
If you want to run the agent **as a service** (`sudo` privilege needed), run 
```
sudo ./svc.sh install
sudo ./svc.sh start
```
Run `sudo ./svc.sh stop` to stop.

Else, to start an interactive session, run `./run.sh` 

In both cases, for the agent to stay alive, the machine must be kept on running.

## Current agent
* Agent `ubuntu16.04-self-hosting` is set up under **cbica-devs** user account, running **as a service** inside the VM inside `crete`. In case the VM or `crete` is shut down or goes to sleep, the agent will stop running. To restart the agent, log into the machine, and the agent will restart automatically.

* Agent `SBIA-PC152` is set up under **Alex's** user account, running **as a service**. In case the machine is shut down or goes to sleep, the agent will stop running. To restart the agent, log into the machine `SBIA-PC152`, and the agent will restart automatically.

# macOS
## Download
Make a directory called `vsts` (anywhere you want the agent located, but keep the path short).

Download the agent at https://vstsagentpackage.azureedge.net/agent/2.165.2/vsts-agent-osx-x64-2.165.2.tar.gz

Extract the archive inside `vsts`.

## Configuration
Inside `vsts`, run `./config.sh`. This will initiate the configuration process.

The organization/server URL is https://dev.azure.com/CBICA/

For authorization method, select **PAT** (default) and the token is `wje6v7sj5ntglbpsexgf3e4nuww2evrytf24wz6oe4btibdr5ijq`

The agent pool name is `macOS` (case sensitive)

Keep `_work` as default and machine name as default (or you can pick one you like, as long as the name has not existed)

## Running the agent
If you want to run the agent **as a service** (`sudo` privilege needed), run 
```
sudo ./svc.sh install
sudo ./svc.sh start
```
Run `sudo ./svc.sh stop` to stop.

Else, to start an interactive session, run `./run.sh` 

In both cases, for the agent to stay alive, the machine must be kept on running.

## Current agent
Agent `cbica-osx2` is set up under **NgoPh** user account, running **interactively**. In case the machine is shut down or goes to sleep, the agent will stop running. To restart the agent, log into machine `cbica-osx2`, find the agent inside user **NgoPh**, and rerun the agent using one of the methods described above.

Other information can be found [here](https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/agents?view=azure-devops&tabs=browser)