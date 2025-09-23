In the general tab, you define the directories used by OneTrainer.

<img width="801" height="557" alt="general" src="https://github.com/user-attachments/assets/1a736b6d-088b-4bd7-922c-d04e3907367b" />

* `Workspace Directory` (default - workspace/run): required, this directory will contain the samples generated during a training, the training settings, the backups and tensorboard logs. You can use a single folder or create a folder per project. The second option might be useful if you work on several projects/tries.
* `Cache Directory` (default - workspace-cache/run): required, used during runtime to store your cached images and text.
* `Continue from last backup` (default - off): when enabled it will use the last backup from the selected workspace.
* `Debug Mode` (default - off): switch to debug mode. This will provide you with data and images of what OneTrainer is doing including the images (predicted vs actual) of the training step. Note you can manually enable and disable the debug mode during training.
	* Debug images are generated from the .pt (pickled tensors) file. This means they will go through the VAE of the model when they are saved as images.
	* As a result, these images can be of lower quality than expected, but are NOT the images before being sent through the VAE.
* `Debug Directory` (default - debug): optional, only required if you switch on the Debug mode. 
* `Tensorboard` (default - on): Whether to start Tensorboard when training is started. Tensorboard is used to see statistics of your training runs.  All Tensorbaord runs in a current workspace will be available for viewing.
* `Expose Tensorboard` (default - off): This will move Tensorboard from the localhost to be exposed to the rest of the network.
* `Always-On Tensorboard`: This starts the Tensorboard and allow you to open it for a finished training (Tensorboard logs from the Workspace Directory).
* `Validation` (default - off): This will enable validation steps and add a card in the tensorboard if you are using it
* `Validate after`: A free text field to input a number for how often you would like to validate.  Units are selected using the accompanying dropdown. 
* `Train device` (default - cuda): A free text field for choosing the GPU to train on. Multi-GPU training is not possible, but it is possible to choose which GPU to use (example: cuda:1)
* `Temp device` (default - cpu): A free text field for choosing where models will reside when not in use.  The default is CPU memory (RAM). To disable this option, the train device can be used (i.e. cuda).  

[Go Back to Tabs](https://github.com/Nerogar/OneTrainer/wiki/The-Program)