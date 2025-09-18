## Step 1: Install Docker
Access [this page](https://docs.docker.com/desktop/?) and scroll to the bottom for installation links. Select your OS and proceed. If using Windows, do not install from the Microsoft Store. 

## Step 2: Install Git
- **Windows**: Follow [this link](https://git-scm.com/downloads/win)
- **Mac**: Run `git --version` in *terminal*, and proceed with installation if prompted. 

## Step 3: Gain Access 
You can gain access to the Git repo (UDMarsRover) using [this form](https://forms.gle/SGQeb3xqw43zVAnp8). An admin will add you to the repo when your response is submitted. Please complete all sections of the form before requesting access. 

## Step 4: Clone the Repository
You will need an ssh key connected to your account to contribute to the repository. Please follow [these instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to do so. After creating the key, follow [this guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?platform=windows) to connect it to your GitHub account.

Once the ssh key has been added to your account, clone the repository in a command line:
```sh
git clone git@github.com:UDMarsRover/UDMarsRover.git
```
## Step 5: Download VS Code
You can download VS code [here](https://code.visualstudio.com/download).

## Step 6: Test the ROS 2 Dev Container
Create your own branch when you join. You can use this branch later for patches and quick changes. To start, you may use it for experimentation. 

Once in the repository in your command line (use `cd` commmand, `cd UDMarsRover`), run the commands line-by-line:
Note, replace `<firstname>` with your first name and `<lastname>` with your lastname, like `john-doe`
```sh
git checkout dev # Checkout the dev branch from GitHub
git checkout -b <firstname>-<lastname> dev # Create a new branch from dev and check it out
git push -u origin <firstname>-<lastname> # Push your branch to the origin (GitHub)
```

In VS Code, go to `File > Open Folder` and select the UDMarsRover folder containing the repository. Then, click the button in the very bottom left corner of VS code and in the menu, select `Dev Container` to install the extension. Then click `Reopen in Container`.

This will build a docker container with ROS2 preinstalled. In VS Code, select `Terminal > New Terminal` from the top menu bar (it may be hidden behind three dots). You are now in an Ubuntu terminal with ROS2. Continue to the next step to learn how to use it.

## Step 7: Understand ROS
- Follow the [ROS 2 Documentation](https://docs.ros.org/en/humble/index.html).
- Use [this interactive tool](https://robotics.rkuederle.com/ryterm/bootcamp.html) to familiarize yourself with ROS 2 concepts. 

## Step 8: Begin Working
Now that you have the environment setup, you can start coding. Within Visual Studio Code, there are many graphical git tools that supplement the command line interface.
- To make commits, follow [this](https://code.visualstudio.com/docs/sourcecontrol/overview#_commit).
- To create and switch branches, follow [this](https://code.visualstudio.com/docs/sourcecontrol/overview#_branches-and-tags).
- For some other useful functions, check out [this](https://code.visualstudio.com/docs/sourcecontrol/overview#_git-status-bar-actions)


