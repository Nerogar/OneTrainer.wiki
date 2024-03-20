### Sampling
The sampling tab is where you can control what samples you want to create and when.
![image](https://github.com/Nerogar/OneTrainer/assets/132208482/3056963c-3a00-4b95-97b7-feb496083033)

On the main tab you can do the following:
* Sample after X Y. In this, x is an integer and y can be any of the following Epoch/Step/Second/Minute/Hour/Never/Always. Note that Never and Always are special and ignore the integer input.
* Choose the Picture format. The default is JPG. Also available is PNG
* Sample now. When you press this button, OneTrainer will sample at the next available opportunity
* Manual sample. Pressing this button will open the manual sample window, see more info below.
* Non-EMA sampling. Enabling this toggle will allow generation of EMA and non-EMA sampling when EMA is used.
* Samples to Tensorboard. Enabling this toggle will allow samples to be loaded as part of your Tensorboard run data.


* Note - This tab can be updated during training and will update your samples and frequency when you make changes. This can lead to unattended consequences if you start to setup your next runs samples, and your current training starts a sample generation run.
