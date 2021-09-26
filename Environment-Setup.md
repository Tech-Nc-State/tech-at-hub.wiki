The following technologies are needed to develop on Tech@Hub
1. .NET 5 SDK
2. Angular
3. Docker (and for Windows, by extension, WSL2)
4. MySQL

# .NET 5 SDK
This is the cross platform software needed to develop C# applications with .NET Core. You can install it [here](https://dotnet.microsoft.com/download/dotnet/5.0). Download the SDK. This is for .NET 5, but we will probably transition to .NET 6 when it releases this November.
The installation should be straightforward. It will give you access to the ```dotnet``` command on your terminal. This command will be useful if you choose not to use Visual Studio for development.

For those coming from Java, the .NET SDK is similar to the JDK you had to install at the start of 116/216.

### Visual Studio
I recommend using [Visual Studio](https://visualstudio.microsoft.com/downloads/) when developing the backend. It is available on Windows and Mac. Sadly, Visual Studio for Mac is not as "good" as on Windows (so I've heard), but it should suffice. Feel free to install the 2022 preview version if you want, I've noticed it runs a bit faster than 2019.

### VS Code
If you don't want to use Visual Studio, you should be able to use VS code. I've never done this, but it should be possible. You will need to make use of the ```dotnet``` command to build/run/test the backend.

I wouldn't recommend using any other IDE than these two.


# Angular
Angular is a platform for developing web pages with HTML, CSS, and Javascript. Javascript is the the language of the Web Browser. Web Browsers have Javascript interpreters built into them, which is how the JS code runs. Angular actually uses Typescript, which is then compiled to Javascript. Typescript is pretty similar to Java and shouldn't be too hard to pick up.

To install Angular, install [Node.js](https://nodejs.org/en/download/). I mentioned previously that Web Browsers have Javascript interpreters built into them. You can think of Node.js as a standalone Javascript interpreter. If you complete the standard install of Node.js, it will also install the Angular CLI (don't uncheck this option). This is all you need to do to install Angular.

To test if the installation was successful, you should be able to run the command ```node -v```, ```npm --version```, and ``ng --version``` on your command line. ```ng``` is the command to access the Angular CLI, which you will occasionally use when developing the frontend.