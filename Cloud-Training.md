WIP
This feature allows training on the cloud on Runpod and any remote Linux server.

![grafik2](https://github.com/user-attachments/assets/8c2033d4-fd7b-46a5-8cb4-9579b88b7159)

# Description
It was already possible to train on a remote server or Runpod with command line interface. With this new tab you can train remotely by using the OneTrainer UI. It's the user friendly option. 

You set your training configuration as usual. Define the remote server and options, when hitting "Start Training", it will upload the concepts and training configuration to the remote server. During the training it will download the remote workspace locally so you can view samples, call the Tensorborad, access to backups and saves as you would do like for a local training.

During the training, you will see its progression (epochs/steps). You can stop your local OneTrainer instance, swith off your computer, the training will continue in the Cloud. When starting again your local OneTrainer, it will synchronize the remote workspace so you don't loose any info.

After the training, it will either stop or delete the pod (when using Runpod).

Every field on this tab a very descriptive tooltip. This page is made to make it's usage even simpler.

# Usage
## Training on Runpod

Choose Type: RUNPOD.

First create a [secret](https://docs.runpod.io/pods/templates/secrets) in Runpod, it will serve as API Key to acccess your Runpod account. Set it as the API Key.

Create a Huggingface token if not already done for using SD3 or Flux. Set it as the Huggingface token.

Now, you have the option to use an existing pod or to create a new one.

### Use an existing pod.



