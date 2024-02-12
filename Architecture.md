# System Architecture
This wiki page describes the architecture of Tech@Hub, detailing what all of the components are, what they do, why they were chosen, and how everything works together. Additionally, you can find details on how everything works together when run in a Docker container.

## What is System Architecture?
A [system architecture](https://en.wikipedia.org/wiki/Computer_architecture) is the fundamental layout of how a system is designed. This includes how the overall systems work together in our project, and includes our [technology stack](https://www.g2.com/articles/what-is-a-tech-stack), which include the specific libraries, frameworks, and languages we use for our project.

## Our Architecture
Below is a diagram of our system's architecture at a high level.

![Tech@ Arch(1)](https://github.com/Tech-Nc-State/tech-at-hub/assets/43428231/afb2cc03-9dd9-438f-bb9f-1546c1504916)

Note that while this diagram shows everything running on one machine, the same interactions into Docker are true for any machine interacting with it.

Any arrow passing through nginx is being properly routed to the right server internally. No server other than nginx is exposed to the outside.

# Tech Stack
## Backend
Our backend is comprised of the following technologies:
* .NET
* C#
* Docker
* Git Server
* nginx
* MySQL
* Swagger

### .NET
.NET is a framework used for applications, and is programmed in C#. We use this in our project as our backend framework from which our backend server runs on.

### C#
C# (pronounced C-Sharp) is a programming language developed by Microsoft that is staticly and strongly typed, is higher-level, and supports object oriented programming. It's very similar to Java, which is the main language taught at NC State, and so was chosen in order to onboard newer developers faster. We use it in our project to write for .NET applications, which we use as a backend.

### Docker
Docker is a containerization software, but what does that mean? As a software, Docker lets each component of our application run in its own little virtual machine (VM). This let's each component think that it runs in its own little computer, and is networking with the other components, all while everything is really running on the same machine. 

The main advantage to using Docker is for quicker, painless deployment. As you may see from our [Environment Setup](https://github.com/Tech-Nc-State/tech-at-hub/wiki/Environment-Setup-2023), there are a lot of pieces that must work together to make a project like this work. Docker simplifies this by running these VMs (known as "containers") in a predictable environment. This helps us run Tech@Hub no matter what OS the host machine is actually running!

### Git Server
On the backend, we run a separate Git Server that actually handles the Git commands. This lets you use Tech@ Hub as any other Git host from the command line! The frontend works as a fancy wrapper to visualize it, in conjunction with our backend.

### nginx
nginx (pronounced engine-X) is a web server. It acts as a wrapper for both our frontend and backend to make it seem like both are coming from the same place when viewed externally (i.e., from within the Docker containers). It's also what's responsible for serving the webpages and routing the API requests to the correct servers within the containers.

### MySQL
MySQL is a simple database management system (DBMS) that allows data to be stored and retrieved in a standard, programatic manner. We use MySQL to store metadata about our users, repositories, and other persistent data. Anything stored in here will stick around if the server is restarted, which we want!

If you're developing Tech@ Hub, the data for it can be viewed using MySQL Workbench.

### Swagger
Swagger is a REST API documentation tool. It helps to test that an endpoint is visible, somewhat documented, and that a developer can test that it works.

## Frontend
Our frontend consists of the following technologies:
* HTML
* CSS
* Material UI
* React
* TypeScript
* Vite

### HTML
HTML is the backbone of the web and provides most of the structure found on websites. We actually use HTML very little in favor of making everything dynamically with React and JSX. See more info below.

### CSS
CSS is a language of styling. It tells elements what to look like, and is very flexible, including animations and more. 

However, keeping a consistent style can be hard, so frameworks exist to have a stylistic baseline to build from without needing to necessarily be graphic designers. That's why we use Material UI.

### Material UI
Material UI is a CSS Framework which is developed by Google. As such, many of the components (like buttons, text, etc.) look rather similar to the design language seen in Google and Android apps. Since the designs are already so pervasive, using Material UI helps to give our application a uniform design language consistent with industry right out of the box. It's quite nice!

### React
React is a frontend framework that makes developing application frontends in JavaScript more modular and object-oriented. React lets developers make "components" that can be re-used, put together, and dynamically created into very smooth and interactive websites. 

React supports the use of "JSX", which is like JavaScript but which can return HTML components as well, allowing for websites to be built up entirely from React components.

To learn more about React, check out [this tutorial](https://react.dev/learn)

### TypeScript
TypeScript (TS) is a special flavor of JavaScript that enforces types. This helps developers by making sure an object type is what you think it is. By default, everything in JS is just an object, and that can make things harder to debug. TypeScript works with the editor to enforce consistency.

#### But wait, what's a JavaScript?
JavaScript is the programming language of the Web. Any website that has any interactivity almost always uses JavaScript (also known as JS). TypeScript code eventually compiles down into JavaScript to be ran by the browser.


