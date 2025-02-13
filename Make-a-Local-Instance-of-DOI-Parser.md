# Copying the Program to Your System

For the most up-to-date version on my software, please consult my GitHub: https://github.com/ptvrdy/doi-parser 

The GitHub repository contains all my code and an instructional README on how to use this program. Copy this code to your system by cloning the repository or download the repository as a .zip file. Extract this file in a place you will remember. This will not update the program if there are any updates to the code/repository. To update the repository, read the next section.

![download](https://github.com/user-attachments/assets/8fb29e6c-0bb1-49ca-8658-dd79d26061d5)

## Updating your Local Copy of the Program Automatically
**Warning: This method is for advanced users. Please ensure you have GitBash installed on your machine.**

It is possible to have a local copy of the repository on your computer and program it to automatically update if the repository changes. Use the following instructions to update your repository periodically.

### Step 1: Open GitBash in the folder you wish to Clone the Repository
You can clone the repository using the git clone command

`git clone https://github.com/ptvrdy/doi-parser.git`

### Step 2: Setup Upstream Remote
Adding an upstream remote keeps your local copy in sync with the repository. 

`cd REPOSITORY
git remote add upstream https://github.com/ptvrdy/doi-parser.git`

### Step 3: Manually Check for Updates
By running the following code, you can manually check for updates between your local copy and the github repository.

`git fetch upstream
git merge upstream/main`

### Step 4: Automatically Check for Updates
To automatically schedule updates, you can create a bash file using the following code and regularly run it yourself manually or you can schedule it using Windows Task Scheduler.

`#!/bin/bash
cd /path/to/your/local/repository
git fetch upstream
git merge upstream/main`

## Installing Additional Python Libraries
The Python coding language had additional functional and information packages known as "Libraries." Python libraries are not automatically installed when installing python and python systems. To install these libraries, you will first need to install "pip." Pip is a package management system that helps you install other python libraries easily. 

### Installing Pip
To install Pip on your computer, follow this step-by-step video tutorial on how to install pip. Ensure you already have the latest version of python installed on your computer. Please contact IT to install python on your computer (or you can install it yourself using your PIV card credentials). 

**If you have CURL installed on your Machine**
Use the video below

`curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py`

[https://www.youtube.com/watch?v=fJKdIf11GcI](How to Install PIP in Python 3.10)

**If you do not have CURL installed on your Machine**
Download [get-pip.py](https://bootstrap.pypa.io/get-pip.py) (the same link at the CURL link above), being careful to save it as a .py file rather than .txt. Then, run it from the command prompt:

`python get-pip.py`

## Install Required Libraries
After installing Pip, you will need to install additional libraries for DOI-Parser to work. To install these libraries, open Command Prompt and change directories to the folder where your DOI Parser program is located. If you are not sure how to navigate to that directory, follow the "[Opening Command Prompt and Navigating to the Correct Directory](https://transportation.libguides.com/c.php?g=767202&p=10111915#s-lg-box-wrapper-37532772)" step below and then come back to this step. Once you are in the correct directory, type the following command.

`pip install -r requirements.txt`

If you are in the right directory, have installed pip, and have typed the command correctly, you will notice the additional libraries being installed. Once you have installed those libraries and your CSV is ready, please proceed to "[Running the DOI Parser Python File](https://transportation.libguides.com/ntl_data_services/doi-parser#s-lg-box-wrapper-38868479)."

## Creating your Own Config
When downloading the GitHub repository to your machine, the config file will not download correctly. **Before running this program on your machine, you must add a config file with your own institution's DataCite login for the program to work.**
