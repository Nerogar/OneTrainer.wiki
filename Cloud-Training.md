WIP
This feature allows training on the cloud on Runpod and any remote Linux server.

![grafik2](https://github.com/user-attachments/assets/8c2033d4-fd7b-46a5-8cb4-9579b88b7159)

# Description
It was already possible to train on a remote server or Runpod with command line interface. With this new tab you can train remotely by using the OneTrainer UI. It's the user friendly option. 

You set your training configuration as usual. Define the remote server and options, when hitting "Start Training", it will upload the concepts and training configuration to the remote server. During the training it will download the remote workspace locally so you can view samples, call the Tensorborad, access to backups and saves as you would do like for a local training.

During the training, you can stop your local OneTrainer instance, swith, off your computer, the training will continue in the Cloud. When starting again your local OneTrainer, it will synchronize the remote workspace so you don't loose any info.

After the training, it will either stop or delete the pod (when using Runpod).