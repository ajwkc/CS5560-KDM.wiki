In this assignment, we will introduce the basic `git` commands that allow us to upload our work onto GitHub. The general workflow is as follows:

1. Create a new repo on GitHub
2. Clone the repo onto our local machine
3. Create and edit a new project within the repo
4. Add, commit and push the edited project using git

To create a new repository on GitHub, we need to log into our GitHub account and click on the green "New" button on the left hand side of the page. After entering the repo's name, and selecting the default options, our newly created repo will look like this:

![The repo is alive](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP1/01.png)

It's time to get this remote repository onto our machine. Entering our terminal, we need to navigate to the local directory where we'd like our repo to live. I am simply going to clone this repo into my machine's `home` folder.

![Stand back, cloning in action](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP1/02.png)

Here I enter the command `git clone <repo url>`, and the repo is downloaded onto my machine. Not only that, but the local repo points to its remote repo, which will allow me to `push` to GitHub any changes I make locally.

Now I'm going to use an IDE to make a test project. In this example, I'm using IntelliJ IDEA to create a barebones Scala project.

![All great stories begin on the first page](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP1/03.png)

After selecting "Create New Project", I'll want to start a new Scala project with "sbt" selected. If Scala is not available as a project type, you'll need to create a blank project, then navigate `File > Settings > Plugins` and download the Scala plugin.

![Presets, plugins, pure fun](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP1/04.png)

I'm creating my first project, called "ICP-1", inside of the repo I just cloned.

![Destination: imagination](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP1/05.png)

With our project created, we need to prepare all of the edited files for upload. Navigate to the repo we've cloned onto our machine. Since we used `git clone`, a `.git` directory already exists, so there's no need to use `git init`. Instead, we'll use the following commands:
* `git add .` adds all edited directories, sub-directories and their files to the branch
* `git commit` commits those files to the branch, preparing for upload
* `git push origin master` sends the files and updates the remote repo

![Easy as that](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP1/06.png)

We have successfully pushed our edited repo to GitHub. Great job.