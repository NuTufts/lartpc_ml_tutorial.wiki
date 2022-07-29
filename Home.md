IAIFI 2022 Summer School - Hackathon Option - Particle Classification in Liquid Argon Time Projection Chamber Detectors

This repository contains simulated data of single particles traversing a liquid argon time projection chamber (or LArTPC).

LArTPCs are a type of detector being used in several current and future neutrino experiments. Current experiments include MicroBooNE, SBND, ICARUS, ProtoDUNE, ArgoNeut. In the future, an extremely large LArTPC will be used for the Deep Underground Neutrino Experiment (DUNE).

Simulated data along with simple tools to lead the data for pytorch has been provided. Below are instructions to run the scripts using the Google Colab allotment provided.

# Set up your Google Cloud account and start a compute engine instance

The first step is to setup your Google cloud VM instance and connect a colab notebook to it.  You should have received an email about claiming your Google cloud credits for the summer school. 

Please follow the instructions in slides linked in the email.  Be sure to follow the [link](https://research.google.com/colaboratory/marketplace.html) on the last slide on how to create a compute engine instance.

One way to connect to the instance is to open the colab notebook (location in next section) and use the menu in the upper right hand corner to connect your running computer instance. Pick `Connect to a custom GCE VM`.

![](https://raw.githubusercontent.com/NuTufts/lartpc_ml_tutorial/main/wiki_images/connect_instance_menu.png)

# Make a copy of the Colab notebook

The notebook and data can be found at the following public [google drive folder](https://drive.google.com/drive/folders/1uCXt81lJNRJncGbkOFZjSMMaAXqjY79w?usp=sharing).

This folder should be read-only, so you need to make a copy of the co-lab notebook. Right-click on the notebook `LArTPC_Example.ipynb` and choose `Save a copy`.  

NB: I think this will prompt you to save it somewhere on your google-drive. If you're getting errors, left-click once on `LArTPC_Example.ipynb` to highlight it, then type `CRTL-C` to copy it to your clipboard. Then go to the folder in your google drive area and paste it there with `CRTL-V`.

# Get the Data

The notebook and data can be found at the following public [google drive folder](https://drive.google.com/drive/folders/1uCXt81lJNRJncGbkOFZjSMMaAXqjY79w?usp=sharing).

Right now the only solution I could figure out was to download the files to your laptop, then upload them to your instance.  There is probably a way to mount the google drive, but I have not figured it out. (Let me know if you have instructions on how to do this!)

### Download the data to your local machine and then manually upload it to your instance. 

Go to the google drive folder and download the two tar files by right-clicking and choosing download.

Then on the left tool bar, there is a folder with a drive icon. When you click on it, you'll see a panel showing the files in the `/content`.0

NB: The notebook has some cells to try and download the files from the google drive. Seems to only work for the validation data.


### Mount your google drive to the colab (not working)

NB: This isn't working right now.

If you have a google drive account -- or are willing to set one up -- you can avoid copying the data to your local machine.  First, create a shortcut of the shared folder to your personal google drive. You may do this by right-clicking on the folder name near the top of the webpage. There should be an option to create a short-cut.

![](https://raw.githubusercontent.com/NuTufts/lartpc_ml_tutorial/main/wiki_images/drive_shortcut_crop.png)








