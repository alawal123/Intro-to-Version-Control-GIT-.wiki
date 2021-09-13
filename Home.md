Welcome to the Intro-to-Version-Control-GIT- wiki!

<h1> 1. Getting Started with Git</h1>

Download GIT for windows [link](https://desktop.github.com/)

Download GIT for all platforms [link](http://git-scm.com/download/)

Install GIT for Linux with the following command `apt-get install git`

If your installation is successul, check the version of the GIT on terminal

		git --version

- Screenshot

 
![image](/uploads/9a49ca1ce5f2f25df68bf5ac35cfda6b/image.png)

<h1> 2. Configure your Name and Email </h1>


Register with GIT to set the default name and email to be associated with your commit


                git config --global user.name "myName"
                git config --global user.email "myName@gmail.com"

<h1> 3. Creating Repository </h1>
Create new repository (directory) for git activities, you can create local directory in your PC or remotely in your GIT workspace.

Type this command on terminal: mkdir `name of your repository`

                
  
                mkdir webProject
![image](/uploads/c632496aded5bef25ae7fbc63852e408/image.png)
<h1>4. Initialising Repository </h1>

With the created repository start tracking your project with git:
  
                cd webProject
                git init
                

![image](/uploads/2d72b646e87581c1fda5cab15af66301/image.png)

<h1> 5.Checking the status </h1>

To check the status of your created git repo
                
                git status

![image](/uploads/2047fc212b800876779b677e150aab2b/image.png)

<h1> 6a. Add files to your repo for tracking</h1>

Use `touch` to add files to the repo. Alternatively, you can drag and drop or copy files to the repository.

![image](/uploads/adca60760170837acfee6d7494b92e75/image.png)

- Staging: To make git aware of your files for tracking use `git add`. This is the initial preparation for a commit. Any file that is staged means that it is ready to patriciate in git tracking and tracing.

                
                git add <filename>
                git add index.html

![image](/uploads/d4bd5b5a9ed41b3cb70ddc1ec0108089/image.png)

The font colour changes from red to green, showing that git is now aware of the file.

<h3> 6b. Make some changes in your created file and use `git status` to track the changes. </h3>
![image](/uploads/fc8352e63c40ff7e1c711af13976832c/image.png)

Now you can see the highlight text in red showing that the file has been modified.

<h1>7. Commit</h1>
Commit is used to record the changes in the repository. With `commit` any file will be tracked using git and any changes will be logged with timestamps and details of the amendments.

                          git commit -m " custom message"
                          git commit -m "Adding headers"

![image](/uploads/c17f0eb1417588918d2965507b385d68/image.png)

<h1> 8.Log </h1>
To see details of the commits and changes made to a file, git log is used. It shows the id, timestamp, commit message and details of the user that made the changes for the purpose of transparency and accountability.



![image](/uploads/be6aca1d2f7a848232c1d1362dab90be/image.png)

<h1> 9. Cloning </h1>

You can clone a repo of projects that you are interested in whether they are local or remote. Go to github and search for projects of your choice, click code on the page and copy the given URL. There are three steps in cloning a repo:

                                       git clone <URL of the repo>

- Create a new directory
- Access the directory
- Clone the repo 

                                       mkdir pythonProject
                                       cd pythonProject
                                       git clone https://github.com/carbonstokes/Small-python-projects.git

![image](/uploads/ca26b8f9fea718b5a08088037311f960/image.png)

<h3>9a. Check for the cloned repo </h3>
Use `ls` to check for the clones repo, all the files now are saved to your local repository.


![image](/uploads/79c5fd50365408611186ae841e9b1ce7/image.png)

<h1> 10.Branches  </h1>

Branch creates a version of the main repo so that developers can work independently with their own identical repo. You can create as many branches as you want, depending on the need and context. This comes in handy when working in teams and implementing new features in your project.

First use `git branch` to check the numbers of the branches.

                              git branch 
![image](/uploads/6d338559e6508327cdd7ebeff57a1b86/image.png)

You can see that there is only one branch which is the master. Now let us create another branch with the following syntax.

                               git branch <name of the branch>

                               git branch team_1

![image](/uploads/2cb50d4cf40ef77e68b5e0dc9d7baa2d/image.png)

Now you cans see the new created branch along side the master branch. 

<h3> 10a. Move from one branch to another </h3>
To move between branches use: 

                                       git checkout <branch name>
                                       git checkout team_1

![image](/uploads/40bfa3646255f6832d616c6c3ca0b417/image.png)

You can see the terminal prompt changes from master to team_1 indicating a move from the master to the second branch.

<h3> Merging Branches </h3>

After working on your created branches as developers, for example making changes to your project. A time will come where you will integrate all other branches into one repository. This process of combining different branches in to one harmonious one is called Merging.

                            git merge <branch name>

These are the steps:
- Make changes in a branch
- Commit the changes
- Merge the current branch with the master branch

## Make changes in a branch.

![image](/uploads/33ec8a7529fbeb00f93b4b05b8405403/image.png)

## Commit the changes.

![image](/uploads/ffb57d9a744d693d1631fcbc8b5d4782/image.png)

![image](/uploads/dabc18d8beadc49040c3c986abbca7c0/image.png)

## Merge the current branch with the master branch.

![image](/uploads/d9f28f2b74f536d4fc8e563e533c998c/image.png)

## 11. Git Pull

This is used to receive data from Git repository. It fetches and merges changes from the remote server to your local working directory. The `git pull` command is used to pull a repository. This is the syntax

                            git pull <remote repository URL>

For example when working in a team, a team member can send an update about a new commit. All other team members can then pull that changes to their local repo using 'git pull'. 

![image](/uploads/074dbd24bfc62426f29e1e8fbc5b344d/image.png)

## 12. Git Push

This allows you to upload local repository content to a remote repository. For example you have implemented some changes in your branch locally, and you want to share it with the team. 

                                        git push 

Every time you push into the repository, it is updated with some interesting changes that you made. If you do not specify the location of a repository, then it will push to default location at origin master.
                                  $ git push origin master 

 To achieve this:

- Clone a remote repo
- Make some changes and commit
- Push the code

## Clone a remote repo

![image](/uploads/6cf72bdf348999c3df83ba36966a64cc/image.png)

## Make some changes

![image](/uploads/a38444221ec6c7abe315e55230549ceb/image.png)

## Push the code to the origin (remote repo)

![image](/uploads/efdbf9834f163f274d53dc59881da205/image.png)

On checking the remote repo, the changes now reflect on the affected file(s).