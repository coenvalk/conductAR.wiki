The following describes how to install all the necessary dependencies and packages to run the conductAR program for some of the most popular operating systems.

# Ubuntu
## Music Playback Module

Before you install the python dependencies, you will need the following packages:

```bash
sudo apt-get install -y libasound2-dev libjack-dev timidity
```

These are all necessary packages for getting music playback of `.midi` files working in the python libraries.

## Tensorflow Object Detection API
To track hand movement, this project makes use of [tensorflow models'](https://github.com/tensorflow/models) [Object Detection API](https://github.com/tensorflow/models/tree/master/research/object_detection). Follow [this link](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md) to install the object_detection api, and make sure that the research and slim are in the PYTHONPATH while running this program.

## Python Dependencies

`requirements.txt` has all of the python dependencies. Install them with
```
pip install -r requirements.txt
```

# Windows
TODO

# Mac OS
Hey, if you are a Mac developer, we need you to help us write this part of the installation guide!