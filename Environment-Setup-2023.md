Documentation Last Updated: 10/23/23
# Developer Setup
The following technologies are needed to develop on Tech@Hub
1. Git 
2. .NET 6 SDK
3. React
4. Docker (and for Windows, by extension, WSL2)
5. MySQL

# Git
Follow [this guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to install Git!

For Windows users, you can also use a shortcut link [here](https://gitforwindows.org/). Either installation path will work.

For windows users, the default values for everything should be fine; there should be no extra configuration required. Just run the installation as is!

# .NET 6 SDK
This is the cross platform software needed to develop C# applications with .NET Core. You can install it [here](https://dotnet.microsoft.com/download/dotnet/6.0). Download the SDK. This is for .NET 6.
The installation should be straightforward. It will give you access to the ```dotnet``` command on your terminal. This command will be useful if you choose not to use Visual Studio for development.

FOR MAC: ```brew install --cask dotnet```

For those coming from Java, the .NET SDK is similar to the JDK you had to install at the start of 116/216.

### Visual Studio
I recommend using [Visual Studio](https://visualstudio.microsoft.com/downloads/) when developing the backend. It is available on Windows and Mac. Sadly, Visual Studio for Mac is not as "good" as on Windows (so I've heard), but it should suffice. To support .NET 6, get the 2022 Community Edition.

### VS Code
If you don't want to use Visual Studio, you should be able to use [VS Code](https://code.visualstudio.com/download). I've never done this, but it should be possible. You will need to make use of the ```dotnet``` command to build/run/test the backend.

VS Code will also be useful for editing in React.

IntelliJ also works.


# React & Front-End Setup
React is a frontend library for developing websites with HTML, CSS, and Javascript. Javascript is the the language of the Web Browser. Web Browsers have Javascript interpreters built into them, which is how the JS code runs. React allows for pieces of our website to be developed as reusable components, streamlining development and allowing for code reuse.

To install React, install [Node.js](https://nodejs.org/en/download/). What is Node? Well, if Web Browsers have Javascript interpreters built into them, you can think of Node.js as a standalone Javascript interpreter. Installing version 18 is enough, but ideally any version afterward should be good too.

To test if the Node installation was successful, you should be able to run the command ```node -v```, ```npm --version``` on your command line. 

React is not installed standalone; instead, it is installed as a package of our project. To get it set up locally, navigate to your `/frontend/` folder of the project, open a command prompt, and run `npm install`. Since React is already part of our project dependencies (listed in `package.json`), it will be installed automatically. You can verify this with `npm list`. React should be listed.

To run the frontend code, run `npm run dev`. This will run a development server that you can use to edit the frontend. The development server is **hot-reloadable**, meaning that any change saved locally will immediately be visible on the frontend. 

Go to http://localhost:3000 to ensure it's working.

Below is an example of what the frontend looks like, if everything loads properly.
![image](https://github.com/Tech-Nc-State/tech-at-hub/assets/43428231/d01c6d44-4f1d-4e59-aa8e-40ccd45d09c6)

It's reccomended to use [**VS Code**](https://code.visualstudio.com/download) to edit the frontend.

# Docker
Docker is the software that runs containers, sometimes referred to as "Docker containers". Containers are basically Virtual Machines. Docker is an essential tool that every CS student should be able to use. Every component of our app has a Dockerfile so that it may be run in Docker. Keyword there is "may". You can still run the app on your computer without Docker (provided you have installed everything else on here), but Docker provides a way to easily launch the app on any machine, even if the dependencies are not installed.

### Mac
I have never installed Docker on a Mac, but I've heard it is straightforward. Someone who has a Mac should update this documentation section.

### Windows
To install Docker on Windows, you must first install WSL 2 (Windows Subsystem for Linux 2). WSL 2 is a hidden gem of Windows that installs a Linux Kernel on your computer that can easily access the files on your host computer. It's quite useful, and you will see great benefit if you take the time to learn it. Docker requires access to a Linux kernel to run properly, hence why WSL 2 is needed for Windows.

To install WSL 2, follow the instructions in [this article](https://docs.microsoft.com/en-us/windows/wsl/install). Next, open the Microsoft Store app on your PC, and search for a Linux distribution. I recommend Ubuntu. This will install an 'Ubuntu' app on your computer. The first time you open it, it will ask you to create a username and password for your Linux subsystem. The password doesn't need to be hard to guess, but MAKE SURE YOU REMEMBER IT!

For upgrading existing WSL 1 Installations to WSL2, follow the instructions [here](https://www.notion.so/techatncsu/WSL-Windows-Subsystem-for-Linux-25761dde1d0340ba8b872a597f9da35d#86bd9ca45d2040d18880aa00e04b4eb9)

Now you should be able to install [Docker Desktop](https://docs.docker.com/desktop/windows/install/) for Windows. Docker Desktop is a nice GUI application that lets you easily interact with all the containers on your machine. All these features are available on the command line if you prefer that though.

If you are able to launch Docker Desktop, your installation of Docker should be complete.

# MySQL
MySQL is a type of SQL database that we will be using for this project. First, you will want to download the [MySQL Installer](https://dev.mysql.com/downloads/installer/). The installer is a program that you install the rest of MySQL from. After running the installer, you should be presented with a list of items you can install. You will need to install the ```MySQL Server```, ```MySQL Workbench```, and the ```.NET Connector``` (at a minimum). The ```MySQL Server``` is the underlying database service. ```MySQL Workbench``` is a GUI tool that lets you easily interact with your databases. The connector allows our C# code to interact with MySQL.

⚠️ Remember the password you set for the DB! You'll need it!

# Full Stack Test
To see everything working together, run this section!

### Developer Secrets / Configuration
Before running the whole project together, you'll need a `developersecrets.json` in the `\Tech@HubAPI\Tech@HubAPI\` folder.

The contents should be as described. Copy this into a file called `developersecrets.json`, replacing certain things with your own information. DO NOT PUSH THIS TO GITHUB

```json
{
    "ConnectionStrings": {
        "MySqlDatabase": "server=localhost; port=3306; uid=root; password=YOUR_DATABASE_PASSWORD; database=tech-at-hub;"
    },
    "JWT": {
        "SecretKey": "blahblahblahblah"
    },
    "Environment": {
        "Platform": "Windows",
        "GitPath": "C:\\Program Files\\Git\\bin\\",
        "BinPath": "C:\\Program Files\\Git\\usr\\bin\\",
        "DefaultWorkingDirectory": "C:\\Users\\YOUR_WINDOWS_USERNAME\\Documents\\NCSU\\tech-at-hub\\"
    }
}
```

⚠️ Note: The above "Environment" configuration is based on Windows. These locations won't be the same for Linux/Mac.

- ```JWT:SecretKey``` - Can be any string of at least 16 characters
- ```Environment:GitPath``` - Path to your Git binary projects (installed earlier!)
- ```Environment:BinPath``` - Path to your platform common executables
- ```Environment:DefaultWorkingDirectory``` - Path to your root ```tech_at_hub``` folder



### Front End
To run the frontend, navigate to the `/frontend/` folder through a command line and run `npm run dev`.

### Back End
To run the backend, open `\Tech@HubAPI\Tech@HubAPI.sln` in Visual Studio. At the top, click the green start button next to "Tech_HubAPI".
![image](https://github.com/Tech-Nc-State/tech-at-hub/assets/43428231/8763f194-aba4-43e0-8cbb-ccb6c04c6156)

If this launches correctly, you should see the following API screen open up in a new browser window.
![image](https://github.com/Tech-Nc-State/tech-at-hub/assets/43428231/80b317f0-2c59-473d-a3b7-608894091bb3)
This Swagger page documents all of our available endpoints.

To run Unit Tests, go to the top bar and click **Test > Run All Tests**. These *should* all be passing, if you're on `main` branch.


