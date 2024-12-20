**⚠️ WIP - Not available in the master branch  ⚠️** 

_Installation:_

_git clone https://github.com/dxqbYD/OneTrainer --branch cloud_

_install or ./install.sh_

This feature allows training on the cloud on Runpod and any remote Linux server. Make sure to read the limitations and best usage before using it, it will save you time.

Disclaimer: Using Runpod has a cost. This feature has been developed, tested and technically validated by a few contributors.  Get used to it before planning nights and days training.


<img width="1276" alt="cloud" src="https://github.com/user-attachments/assets/5f0b3280-efa5-4430-93ba-2ff4477335f4" />



# Description
It was already possible to train on a remote server or Runpod with command line interface. With this new tab you can train remotely by using the OneTrainer UI. It's the user friendly option and offers some additional advantages like saving models and anything you need locally, stop or delete the pod at the end so no need to worry about extra cost if you go out or for sleep.

You set your training configuration as usual. Define the remote server and options, when hitting "Start Training", it will upload the concepts and training configuration to the remote server. During the training it will download the remote workspace locally so you can view samples, call the Tensorborad, access to backups and saves as you would do like for a local training.

During the training, you will see its progression (epochs/steps). You can stop your local OneTrainer instance, swith off your computer, the training will continue in the Cloud. When starting again your local OneTrainer, it will synchronize the remote workspace so you don't loose any info.

After the training, it will either stop or delete the pod (when using Runpod).

Every field on this tab has a very descriptive tooltip. This page is made to make it's usage even simpler.

# Usage

Enable the cloud training with the Enabled switch (default OFF).

## Training on Runpod

Choose Type: RUNPOD.

First create an API key with Read&Write permissions in your [Runpod user settings](https://www.runpod.io/console/user/settings).

Create a Huggingface token if not already done for using SD3 or Flux. Set it as the Huggingface token.

Create your SSH public and private keys (*) and upload the public key in the [Runpod user settings](https://www.runpod.io/console/user/settings).

(*) On Windows you can create these keys with the command `ssh-Keygen` in a Command Prompt or Powershell. They will be placed in "C:\Users\username\ .ssh", open the public key `id_ed25519.pub` (ed25519 is the default protocol, no matter if you use another) in a text editor to get its value, it's a long text chain starting with ssh-protocol ending with a kind of mail address.

Note: when deploying a new pod it will use a [docker image](https://www.runpod.io/console/explore/1a33vbssq9) with OneTrainer already installed to save the OneTrainer installation time.

Note as current state of development: Do not change the name nor set a password for the SSH keys (just hit enter when prompted). This may be changed in a future PR.
<img width="692" alt="ssh public" src="https://github.com/user-attachments/assets/c024511d-d136-4966-afd9-20c3ad188372">


 
Now, you have the option to use an existing pod or to create a new one.

### Use an existing pod.

Enter your pod id under Cloud ID.

Leave hostname and port empty, keep user as default (root).

Directories: when deploying a pod, the workspace directy is defaulted to /workspace (Volume mount path), so change it only if you changed this value in your pod.

Install OneTrainer: it will install OneTrainer if the /workspace/OneTrainer directory is empty.

Create Cloud: unused.

Cloud Name / Type : unused with an existing pod.

GPU: unused.

### Create a new pod.

Leave hostname, port and pod id empty, keep user as default (root).

Create Cloud: on.

Cloud Name (default OneTrainer): name of the pod.

Type: Community or Secure, see Runpod [https://docs.runpod.io/references/faq#secure-cloud-vs-community-cloud](FAQ) for more info.

Directories: keep it as default.

Install OneTrainer: on.

GPU: First click on the three dots next to it to update the list. Navigate to pods in Runpod and select deploy a pod to see the characteristics, cost and availability for each GPU. Choose a GPU that fits at least your training needs in terms of RAM and VRAM.

## Training on Linux remote server

Same for Runpod but if you do such, we guess what connection parameters are required.

## Common options

Install / Update OneTrainer (ON) and OneTrainer directory (/workspace/OneTrainer): keep everything as default.

File sync method: NATIVE_SCP or FABRIC_SFTP. In case of doubt choose NATIVE_SCP, much faster on Windows, FABRIC_SFTP is the classic method based on Paramiko/fabrik, slower on Windows.

Jupyter password: password for Jupyter access. If you leave it empty, Jupyter doesn't start at all.

Actions on finish / error : either do nothing, stop or delete the pod. Self explicit.

Download Samples/Output Model/Saved Checkpoints... : synchronizing options. Download backups is not recommended but provided as an option.

Delete remote workspace: option to save space on your remote server.

Tensorboard access: either activate the Tensorboard TCP channel and you don't need to download the Tensorboards logs or desactivate the TCP tunnel and you have to download the Tensorboard logs. Note, when not using the TCP tunnel, it is recommended to not expose the samples to Tensorboard to avoid download time.

**Detach Remote trainer** (default off): 
* If selected, the training will keep running on the cloud if you loose the connection or close the local One Trainer instance. At the end of the training it will behave like you set in the option "action on detach finish" . You can synchronize back to the OT by starting again a One trainer instance, it will download the last logs and so the model if finished.

Note: if you can't start the pod because no GPU is available (message in the console), you can start manually the pod on Runpod without GPU, you will be able to connect to it and download the model.

* If not selected, it behaves like a local One Trainer instance, if closing the local One Trainer instance the training is stopped and the pod will keep running.

# Limitations and Best usage

Use SDP attention, much faster on Linux and as pod run on Linux...

Actions on finish/error/detach or not: STOP (safest option), saving cost if you plan to continue trainings in the next days as everything is kept in the pod (OT installation, model, datasets and workspaces).

**Important note**: if you stop manually the training the pod will keep running. It is intentional: by setting up a new training you realize after a few steps that you forget to change some options for sampling, training, whatever. Stop the training, adapt your settings and start it again. Pod is waiting for you and no need to upload again datasets, download models if no GPU are available anymore.

Detach Remote Trainer: ON if you plan to shut down your PC or local One trainer, have an unstable connection, Windows automatic updates or whatever. OFF if you're confident.

SSH uploads can be slow on Windows, think at it when using large datasets or custom models. The workarounds are:

* Using a huggingface path as model. The pod will download it automatically directly from huggingface, no upload. This is the default for any preset, see screenshot for FLux.

![model](https://github.com/user-attachments/assets/61844e77-c457-4dc4-bb3b-69ba44b6c3b6)

* If the model is not on huggingface, upload/download the model file manually to the pod (using Jupyter or Filezilla, wget from civitai, ... ) into the correct path in /workspace/remote/... OT will recognize that the file already exists, check the size and date - if the remote file is >= the local date, it'll skip the upload
* Run OneTrainer inside WSL2. Uploads are fast on linux, including WSL2 on windows

Actually the solution can only perform actions on the remote server. E.g.: Stop, backup now, sample now are working. But editing samples and some training parameters on the fly don't work. It may be implemented in next releases.

So if you realize you need to change a setting (e.g. sample resolution, training setting), better to stop the training, edit the settings and start it again.


# Developing on clouds

Early iterations of new features can require more VRAM than you have on consumer cards. On the other hand, development on rented GPUs can get expensive, even though most of the time the GPU is idle while you are editing python files.

## Set-up private fork of OneTrainer
Create an empty repository (not a fork) on github. Run locally:
```
git clone --bare https://github.com/Nerogar/OneTrainer
cd OneTrainer
git push --mirror https://github.com/your-username/OneTrainer-private
cd ..
git clone https://github.com/your-username/OneTrainer-private
cd OneTrainer-private
git remote add upstream https://github.com/Nerogar/OneTrainer
git remote set-url --push upstream DISABLE
```

## Setting up the cloud
* Start a cloud server
* Login to github on the cloud server using `apt-get update && apt-get install gh && gh auth login`
* Run cloud OneTrainer locally, change settings:
  * OneTrainer Directory: /workspace/OneTrainer-private
  * Install command: git clone https://github.com/your-username/OneTrainer-private
* Start Training
* Stop the cloud cheaply on RunPod. Only disk costs of roughly 0.03 $ per hour remain for 100 GB, while you edit your python files locally.

## Developing
* After editing files, run `git commit -a -m "update" && git push` locally to push the changes to your private repo
* Press "Start Training" again - the remote cloud fetches the changes and trains. "Update OneTrainer" must be enabled.
* Stop cloud
* When you are done, delete the cloud to avoid the disk costs. Next time, repeat the github login above.
* When you are ready to push your changes to a public branch, avoid the long commit history created by the commit commands above. One method is to create a patch using `git diff master > diff-file` in your private repo, and `git apply diff-file` it in your public repo branch.

## Limitations
* If you need pdb `breakpoint()`s, copy the training command displayed after "Start Training" in the local console, and run it on the cloud console
* when you try to resume a stopped RunPod, it is possible that all GPUs on the machine that you have your storage are occupied. If this is a regular occurrance, you can avoid it by using a network storage volumes. See RunPod website.