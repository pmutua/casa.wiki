



# 1. Python Environment Setup[#](https://rasa.com/docs/rasa/installation/environment-set-up#1-python-environment-setup)

Check if your Python environment is already configured:

```shell

   python3 --version
   pip3 --version

```

**Python 3 supported versions**
<blockquote>Currently, rasa supports the following Python versions: 3.7 , 3.8 , 3.9 and 3.10 . Note that Python 3.10 is not currently supported for rasa installations on Apple Silicon. The blocker consists of current inability to update to Tensorflow version >= 2.10. x which is pending the resolution of a Tensorflow bug. 
</blockquote>

[Follow this link to learn more](https://rasa.com/docs/rasa/installation/environment-set-up)


If these packages are already installed, these commands should display version numbers for each step, and you can skip to the next step.

Otherwise, proceed with the instructions below to install them.

**Ubuntu**: 

```shell
   sudo apt update
   sudo apt install python3-dev python3-pip
```

**macOS**

Install the [Homebrew](https://brew.sh/) package manager if you haven't already.

Once you're done, you can install Python3.

```shell

   brew update
   brew install pyenv
   pyenv install 3.8
```

**Windows**

Make sure the Microsoft VC++ Compiler is installed, so python can compile any dependencies. You can get the compiler from [Visual Studio](https://visualstudio.microsoft.com/visual-cpp-build-tools/). Download the installer and select VC++ Build tools in the list.Install [Python 3](https://www.python.org/downloads/windows/) (64-bit version) for Windows.

`C:\> pip3 install -U pip`


### [ONLY FOR M1 Macbook Users][An Unofficial Guide to Installing Rasa on an M1 Macbook](https://forum.rasa.com/t/an-unofficial-guide-to-installing-rasa-on-an-m1-macbook/51342)

Because Rasa uses Tensorflow users have been experiencing some pip-related hardship getting installations to work on the new apple M1 macbooks.
This is a temporary workaround for the situation, but it’s important to emphasis that this workaround is very much temporary.
Hopefully, [these steps won’t be needed in the future when the Tensorflow/pip incompatibilities are adressed](https://forum.rasa.com/t/an-unofficial-guide-to-installing-rasa-on-an-m1-macbook/51342).




# Virtual Environment Setup[#](https://rasa.com/docs/rasa/installation/environment-set-up#2-virtual-environment-setup)

This step is optional, but we strongly recommend isolating python projects using virtual environments. Tools like [virtualenv](https://virtualenv.pypa.io/en/latest/) and [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/) provide isolated Python environments, which are cleaner than installing packages system-wide (as they prevent dependency conflicts). They also let you install packages without root privileges.


[⚠️](https://emojipedia.org/warning/#:~:text=Emoji%20Meaning,to%20BeReal%20%E2%9A%A0%EF%B8%8F%22%20push%20notification.) We will need to install the virtual environment so that we generate the default folders and files for the bot. 

***

<br/>

<img align="left" src="https://user-images.githubusercontent.com/16241851/214778830-4ef397c0-7052-45e6-9631-65a6cca7b21e.png" width="40" height="40"/>**Windows users instructions**

<br/>



```
python3 -m venv env

```

Then run 

`env\Scripts\activate`

Your environment is activated you can now install the rasa library 
If you want to deactivate the environment run `deactivate`

<br/>

<img align="left" src="https://user-images.githubusercontent.com/16241851/214779694-c8a546dd-5b95-466c-9ff8-b370a19fae1d.png" width="40" height="40"/><img align="left" src="https://user-images.githubusercontent.com/16241851/214779999-a8618078-6c9b-4ddc-a349-08c08e23ddc8.png" width="40" height="40"/>**MACOSX & Linux users instructions**

<br/>

```
python3 -m venv env 

```

The you run the following command to activate environment

`source env/bin/activate`

Your environment is activated you can now install the rasa library 
If you want to deactivate the environment run `deactivate`

***

## Installing the Rasa

[⚠️](https://emojipedia.org/warning/#:~:text=Emoji%20Meaning,to%20BeReal%20%E2%9A%A0%EF%B8%8F%22%20push%20notification.) First make sure your pip version is up to date:

```shell
  pip3 install -U pip
```

Once Python is installed, you can install Rasa using pip, the package installer for Python. Open the command prompt or terminal and run the following command:

```shell
   pip3 install rasa
```

## Generate default project files and folders 

Create a new Rasa project: After installing Rasa and its dependencies, you can create a new Rasa project by running the following command:
    ```shell
        rasa init
    ```

This command will create a new directory with the basic file structure for a Rasa project, including the config file, NLU file, stories file, and domain file.

## Test the installation: To test the installation, you can run the following command:
   ```shell
      rasa shell
   ```
This command will start the Rasa shell, which allows you to test the chatbot and see the responses generated by Rasa.

Once you have completed these steps, you should have a working development environment for building a chatbot using Rasa. Remember to keep your packages up-to-date to have the latest features and bug fixes.

## [OPTIONAL] Deploy to Docker 

### Step 1. Create a new file in the root directory

Create the file in the root directory ie. `casa/Dockerfile`


### Step 2. Add instructions in the `Dockerfile`: 

```Dockerfile

FROM python:3.7-slim 

RUN python -m pip install rasa 

WORKDIR /app 

COPY . .

RUN rasa train nlu

# set the user to run , dont run as root 
USER 1001 

# set entry point for interactive shell 

ENTRYPOINT ["rasa"]

# command to run when container is called to run 
CMD ["run", "--enable-api", "port", "8080"]


```
### Step 3. Build the Docker image

   The syntax command `docker build -t <image_name>:<version> .`

   Run the following: `docker build -t casa:v1 .`

**Example output after running command**

This will take a while so be patient [😉](https://emojipedia.org/winking-face/#:~:text=Emoji%20Meaning&text=May%20signal%20a%20joke%2C%20flirtation,emoticon.)

<img width="1078" alt="Screenshot 2023-01-28 at 15 56 27" src="https://user-images.githubusercontent.com/16241851/215267568-77c4c87d-4ecd-45e8-86e2-f226659fa912.png">

  







4. 