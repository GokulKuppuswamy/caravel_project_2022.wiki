**Installation of Openlane with Skywater PDK and Caravel User Project**

Please follow the sequence after successful installation of Ubuntu

Open Terminal Window by pressing `ctrl` + `alt` + `tab`

Go to the Home directory

$`cd`

$`sudo apt-get update`

$`sudo apt update`

Git needs to be installed for Cloning from Repositories

$`sudo apt install git`

**Docker Engine Installation**

> Remove any previous installation of Docker

> $`sudo apt-get remove docker docker-engine docker.io`  

> Check if the System is up to date

> $`sudo apt-get update`

> $`sudo apt update`

> Install Docker using the following command

> $`sudo apt install docker.io`

> You'll then get a prompt asking to press Y/n, Press y

> Install all the dependency packages

> $`sudo snap install docker`

> You have successfully completed docker installation. You can check the docker version

> $`docker --version`

> Pull an image and run docker to check installation

> $`sudo docker run hello-world`

> This should yield a Welcome message in the terminal

**Dependencies Installation**

> **Python3 and Pip installation**

> $`sudo apt install -y build-essential python3 python3-venv python3-pip`

> **Make installation**

> $`sudo apt install make`

**Caravel, Openlane and PDK Installation** 

You can either follow the below sequence or Please look into [Complete Environment Setup](https://github.com/efabless/caravel_user_project/blob/main/docs/source/quickstart.rst)  for up to date installation sequence 

**Setting Up Github Repository** #These are done in the browser

> 1. Go to https://github.com
> 2. Sign in to your account or Sign up if you are new to Github
> 3. Click the Profile icon, on the top right corner
> 4. Click on `Your Profile`
> 5. Switch to `Repositories` tab
> 6. Click New to create a new repository
> 7. Provide Repository Name as you wish, I am using `caravel_project_2022`
> 8. Make sure the Repository is `Public` and Click the checkbox `Add a README file`
> 9. And click `Create Repository`
> 10. Now we need to create an empty project, Switch to `Projects` tab
> 11. Click `Create Project` and provide a title to your project as you wish
> 12. Again go to you `Repositories` tab and Open the Repository which you created just now.
> 13. Click on the `Projects` tab inside that repository and Click `Add Projects`
> 14. Search for the project name which you had created and Add that project to this repository

> Now, a personal Git Token needs to be generated, which can be used as a password to push into your repository.

> 15. Click Profile Icon on the top right corner and Click `Settings`
> 16. On the Left hand side, scroll down and You can see `Developer Settings` option at the last
> 17. Open `Developer Settings` and Click `Personal access tokens`
> 18. Click on `Generate new token` and modify Expiration Date as you wish
> 19. You can check all the boxes except `delete_repo` and Click `Generate token` at the bottom
> 20. Copy and Save the token ID in a text file for Future Reference

> Thus we have completed Github Repo Setup.

**Installation Sequence**

$`cd`

$`mkdir -p caravel_installation`  "You can give any directory name as you wish"

$`cd caravel_installation`

Cloning Caravel_User_Project and Setting up git environment.

#The current tag while the creation of the document in mpw-6b, Please check Caravel_User_Project website for updated tag name

$`git clone -b mpw-6b https://github.com/efabless/caravel_user_project <your_repo_name>`  #Use your repo name, in my case its caravel_project_2022

#The caravel_project_2022 or <your_repo_name> folder would have been cloned

$`cd caravel_project_2022`

$`git remote rename origin upstream`

$`git remote add origin <your github repo URL>`  #Use your Github repo URL

#Create a new branch, and you can name it anything as you wish

$`git checkout -b <my_branch>`

$`git push -u origin <my_branch>`

#The terminal would ask for your Github Username and Password (Provide your Github token instead of password)

#Git Environment is successfully set up, Now Local environment can be set up

#<directory_name> is the name of the directory which we created earlier. In my case it's `caravel_installation`

$`export OPENLANE_ROOT=~/<directory_name>/openlane` # you need to export this whenever you start a new shell or put it in .bashrc

$`export PDK_ROOT=~/<directory_name>/pdks` # you need to export this whenever you start a new shell or put it in .bashrc

$`make setup`

#This make would set up, Caravel, Openlane and PDKS

Incase you get an error in this make, stating that `Got Permission denied for docker daemon` then you should run this make in root user mode.

For that, follow the following steps.

$`sudo -i`

#Enter you sudo password

$`export OPENLANE_ROOT=/home/<your_desktop_username>/<directory_name>/openlane` # you need to export this whenever you start a new shell or put it in .bashrc

$`export PDK_ROOT=/home/<your_desktop_username>/<directory_name>/pdks` # you need to export this whenever you start a new shell or put it in .bashrc

$`cd /home/<your_desktop_username>/caravel_installation/caravel_project_2022`

$`make setup`  #From here onwards, whenever you want to run Openlane flow, you would only be able to run it in root user mode

#After the make file completes running, you can check your installation

$`cd openlane`

$`export CARAVEL_ROOT=/home/<your_desktop_username>/<directory_name>/caravel_project_2022/caravel` # you need to export this whenever you start a new shell or put it in .bashrc

$`make user_proj_example`

#This should pull the example counter design from efabless and run the complete Openlane flow. Sometimes, you may get an error stating that there is a version mismatch for certain tools or Some tools are not installed. If that is the case, you can follow the below steps.

$`cd ../../openlane` #This would be your OPENLANE_ROOT folder

$`make` #This make would again install all the tools

#After running this command, you can go back to caravel_project_2022/openlane directory

$`cd ../caravel_project_2022/openlane

$`make user_proj_example`

#This would result in the successful completion of Openlane flow and user_proj_example gds would get generated.





