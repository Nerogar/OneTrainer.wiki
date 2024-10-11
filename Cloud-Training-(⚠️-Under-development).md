**⚠️ WIP - Behviour not yet implemented ⚠️** 

This feature allows training on the cloud on Runpod and any remote Linux server.

![grafik2](https://github.com/user-attachments/assets/8c2033d4-fd7b-46a5-8cb4-9579b88b7159)

# Description
It was already possible to train on a remote server or Runpod with command line interface. With this new tab you can train remotely by using the OneTrainer UI. It's the user friendly option. 

You set your training configuration as usual. Define the remote server and options, when hitting "Start Training", it will upload the concepts and training configuration to the remote server. During the training it will download the remote workspace locally so you can view samples, call the Tensorborad, access to backups and saves as you would do like for a local training.

During the training, you will see its progression (epochs/steps). You can stop your local OneTrainer instance, swith off your computer, the training will continue in the Cloud. When starting again your local OneTrainer, it will synchronize the remote workspace so you don't loose any info.

After the training, it will either stop or delete the pod (when using Runpod).

Every field on this tab has a very descriptive tooltip. This page is made to make it's usage even simpler.

# Usage

## Training on Runpod

Choose Type: RUNPOD.

First create a [secret](https://docs.runpod.io/pods/templates/secrets) in Runpod, it will serve as API Key to acccess your Runpod account. Set it as the API Key.

Create a Huggingface token if not already done for using SD3 or Flux. Set it as the Huggingface token.


Now, you have the option to use an existing pod or to create a new one.

### Use an existing pod.

Enter your pod id under Cloud ID.

Leave hostname and port empty, keep user as default (root).

Directories: when deploying a pod, the workspace directy is defaulted to /workspace (Volume mount path), so change it only if you changed this value in your pod.

Install OneTrainer: it will install OneTrainer if the /workspace/OneTrainer directory is empty.

Detach Remote trainer (default off): if selected, nothing will get synchronized and you'll need to download the output model manually.

Create Cloud: off

Cloud Name / Type : unused with an existing pod.

GPU: unused.

Actions on finish / Self Destruct : either stop or delete the pod. Self explicit.

### Create a new pod pod.

Leave hostname, port and pod id empty, keep user as default (root).

Create Cloud: on.

Cloud Name (default OneTrainer): name of the pod.

Type: Community or Secure, see Runpod [https://docs.runpod.io/references/faq#secure-cloud-vs-community-cloud](FAQ) for more info.

Directories: keep it as default.

Install OneTrainer: on.

Detach Remote trainer (default off): if selected, nothing will get synchronized and you'll need to download the output model locally.
Create Cloud / Cloud Name / Type : ?

GPU: up to you. Napivate to pods in Runpod and select deploy a pod to see the available GPU and their cost.

Actions on finish / Self Destruct : either stop or delete the pod. Self explicit.

## Training on Linux remote server

Same for Runpod but you need to set SSH access to it.

## Common options

Create a Huggingface token if not already done for using SD3 or Flux. Set it as the Huggingface token.

Download Samples/Output Model/... : synchronizing options.


# Limitations and Best usage

Actually the solution can only perform actions on the remote server. E.g.: Stop, backup now, sample now are working. But editing samples and some training parameters on the fly don't work. It may be implemented in next releases.

So if you realize you need to change a setting (e.g. sample resolution, training setting), better to stop the training, edit the settings and start it again.








