# Module 8 - Build Automation & CI/CD with Jenkins

###  What is Build Automation? 

It's the process of automating: 
- retrieval of source code
- execution of automated tests
- compiling into binary code/build docker image
- pushing artifacts to a repository
- deploying artifacts

Doing this manually would be inconvenient so we have a dedicated build server for this.

### What is CI/CD?

Stand for Continuous Integration / Continuous Development
Goal: release early/often, by automating release cycle

CI - new code changes are continuously built, tested and merged in shared repo
CD - automating further stages of the pipeline and automatically deploying to the different environments including deploying to production

Jenkins is currently one of the most used build automation tools in the industry. Others include GitHub Actions and Azure DevOps Pipelines.

### Intro to Jenkins

- Jenkins is software you install on a dedicated server
- It has a UI to configure your builds
- You need to install all the tools you will need - Docker, Gradle, Maven, npm, etc.
- Configure the tasks (run tests, build app, deploy)
- And configure an automatic trigger of the workflow
- Essential capability of a build automation tool is integration with other tech
- This requires use of plugins
- Plugins for Docker, Build Tools, Repositories, Deployment servers, etc.
- A common DevOps engineer task is to administer Jenkins, to create or help developers to setup build automation jobs in Jenkins

### Jenkins Installation

- 2 ways to install Jenkins: Run Jenkins on a Docker container or install directly on a server OS
- Jenkins is used to build apps so first need build tools installed/configured, depending on the requirements of your apps
- 2 ways to install the tools: Jenkins Plugins or install tools directly on server (OS or Docker image)
- Build job are at the heart of Jenkins
- A job is a task or step in build process
- Freestyle jobs: simple job orchestration; config via UI; limited
- Pipeline jobs: For more complex CI/Cd workflows; divide tasks into stages; config via UI and scripting (pipeline as code); much more powerful
- Jenkinsfile is a text file contains definition of pipeline
- 2 ways to write syntax: scripted or declarative

<img width="1356" height="770" alt="image" src="https://github.com/user-attachments/assets/bd4cbaee-759b-4873-a2b3-9c68640a17a2" />

- Multibranch Pipeline - enables the use of different jenkinsfiles for different branches

<img width="1354" height="764" alt="image" src="https://github.com/user-attachments/assets/284b476e-cfef-4d6c-b203-ecba5699df0d" />

### Credentials

- Jenkins needs credentials for various tasks such; fetching code from git; login to docker reg; SSH to remote server to deploy
- Credential scopes: System. Only available on Jenkins server; Global. Accessible everywhere
- Different types of credential types available

### Jenkins Shared Library (SL)

Used to share parts of pipeline to reuse between projects
Steps:
- Create SL (create repo, write Groovy code)
- Make the SL available in Jenkins globally or for project
- Use the SL in Jenkinsfile to extend pipeline

### Trigger Jenkins jobs

3 ways:
- Manually
- Automatically (trigger when changes happen in repo (webhook)
- Scheduled

### Software versioning

- Each build tool/package manager tool keeps the projects version - you/you team decide how to version apps
- 3 parts of a version - 1.1.0 (major.minor.patch)
- Can add suffix, e.g. 1.1.0-Snapshot. Gives more info, e.g. unstable version. Another e.g. alpha
- Build automation tool can dynamically increase the verion

### Jenkins Best Practices

- Use Pipeline as Code: good for history, working across teams
- Call your Pipeline script the default name, Jenkinsfile
- Non-Setup work should occur within a stage block, makes builds easier to visualize/debug
- Make sure to put #!/usr/bin/env groovy at the top of the file so IDEs, GitHub diffs, etc
properly detect the language and do syntax highlighting for you
- Input Parameter: input shouldn’t be done within a node block. It’s recommended to use
timeout for the input step in order to avoid waiting for an infinite amount of time, and also
control structures (try/catch/finally)
- Use Automatic Versioning
- Store common code in shared library so others can use it

## Demo 1 - Install Jenkins

- I have setup a new DigitalOcean 2 GB droplet and renamed it jenkins-server & mapped to my ssh key
- I configured the server to use a firewall and added a rule for port 22 and 8080 (Jenkins port)
- From VSCode bash terminal, I connected to ubuntu droplet server via: ssh root@46.101.86.72
- I installed Docker on the new server and started a Jenkins container with a named volume
- I initialized Jenkins and connected to it remotely from my local laptop

## Demo 2 - Install Build Tools

- I have logged into Jenkins, navigated to Tools and set Maven v3.9 to install automatically
- Installed npm and node directly on the Jenkins container
    1. Connect to ubuntu droplet server: ssh root@46.101.86.72
    2. Ran docker ps to list docker containers
    3. docker exec -u 0 -it 2f2f0d0755c1 bash (enter container with root user)
    4. Checking what Linux distribution running: cat /etc/issue
    5. Ran: apt update followed by apt install curl (curl will allow us to download a script which contains all commands to install node.js and npm
    6. Ran: curl -fsSL https://deb.nodesource.com/setup_24.x -o nodesource_setup.sh
    7. Ran: bash nodesource_setup.sh
    8. Ran: apt install nodejs (which also installs npm)
  - Installed Stage View Plugin (to break up pipleines into stages for easier troubleshooting) via Jenkins site / Settings / Plugins (with restart)

## Jenkins Basic Demo / Freestyle job

- Setup Freestyle project in Jenkins UI called my-job
- Add build step: Execute shell / npm --version
- Add build step: Invoke top-level Maven targets / Maven Version: maven-3.9 / Goals: --version
- Jenkins / click on my-job / Build Now (failed because no npm installed!)
  - 



