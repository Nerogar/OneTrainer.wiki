> [!IMPORTANT]  
> Native built-in [cloud training](https://github.com/Nerogar/OneTrainer/wiki/Cloud-Training) was released in January 2025 that is significantly easier and more integrated to use (and supported), it also adds valuable options. We recommend using the native option.

With Runpod you set up a virtual instance on the cloud. One advantage is to benefit of a large GPU at a reasonable cost, second as it's running on the cloud you can do anyother activity on your local machine during a training.

1. Deploy a pod.
1. Install OneTrainer
1. Copy your dataset, model and config. Edit the config.
1. Call the `byobu` terminal (you can use whatever shell you prefer) and start your training.


First Create an account on [runpod](https://www.runpod.io/) and top up your account using money. This is necessary to train as its a paid rental service.

Then deploy a pod.
<img width="1083" alt="DEploy1" src="https://github.com/user-attachments/assets/76844e9a-f961-46b7-a5b5-0cfce6d8d5a4">

Select a GPU. They are charged hourly when used, cheapest prices are with the NVIDIA previous gen.
![GPU](https://github.com/user-attachments/assets/2dd22ef9-a8c2-4c21-a4bc-805d17004881)
![GPU2](https://github.com/user-attachments/assets/866612d3-e2a3-41ca-b4af-81118b7c860f)

Choose a template. Here I'm using "RunPod VS Code Server" but others can work. Note there is a template with One Trainer already installed, search for "dxqbyd/onetrainer-cli:0.7", just think to update OT when using it, this template is updated only for major OT updates.

Review and edit the template.
Check on the volume space. OT takes 10GB, then you need to think at your dataset(s), cache and workspace. If you plan to use models from Hugging Face that require a token (SD3, Flux), you can set your HF_TOKEN as an environment variable.

<img width="701" alt="hf" src="https://github.com/user-attachments/assets/51a0f6ff-6eeb-45ca-86c2-3b5b4eb5acc1">

Select a pricing plan and deploy the pod.

![Plan](https://github.com/user-attachments/assets/5509b360-bb95-4b8c-852f-075797c4ba37)

Start the pod with the blue arrow top right.

![Capture d'écran 2024-09-07 102729](https://github.com/user-attachments/assets/ac8a6a02-60ac-443a-a88c-6c00cb82369c)

Before connecting to it, open its parameter again (edit pod), you'll find the password for Jupyter Lab.

![Capture d'écran 2024-09-07 102857](https://github.com/user-attachments/assets/471a2a29-ccd6-471e-8fea-8035ef44fe4a)
<img width="698" alt="edittemplate" src="https://github.com/user-attachments/assets/6efa75fc-40ff-4764-ad11-9621fbbf7a28">

Connect to the pod and choose "Connect to HTTP Service (Port 8888).

![Capture d'écran 2024-09-07 102934](https://github.com/user-attachments/assets/c93a2049-5f3b-4095-bbcd-fc7bbbd9c489)

You'll be asked for the Jupyter password and Jupiter Lab will open.

![Capture d'écran 2024-09-07 103046](https://github.com/user-attachments/assets/00fb5dba-3845-41f3-85a7-5307454f399e)

Open the terminal and install OneTrainer and byobu:

`git clone https://github.com/Nerogar/OneTrainer.git`

`apt update`

`apt install ffmpeg byobu tmux aria2`

`cd OneTrainer/`

`./install.sh`

Later you can update OT with `./update.sh` in OneTrainer directory.

Now open OneTrainer on your local computer and from the UI export your training configuration with the export button bottom right. Save it locally.

Back to Jupyter move under the root folder your config, base model and dataset(s). If you're reading the base model from HuggingFace, you don't need to upload it.
![Capture d'écran 2024-09-07 104359](https://github.com/user-attachments/assets/2e0e9e22-db22-4526-9af1-781838dca95d)

Edit your config to reflect your dataset (and model) location, save it.

![Capture d'écran 2024-09-07 104447](https://github.com/user-attachments/assets/0b7a47fa-8eb8-4aa4-8067-12b8b02fea54)

Make sure to start with the root folder /workspace/ or OT won't find it.

Finally start the training in the OneTrainer Directory:

`byobu`

`source venv/bin/activate`

`python scripts/train.py --config-path "<path_to_config>"`

Ex: `python scripts/train.py --config-path "/workspace/config.json"`

You can stop the training with `Ctrl C` when in the byobu, it has the same effect as stopping a training from the UI: create a backup and save the model.

Et voila !








