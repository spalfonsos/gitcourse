### Here I am gooing to save all the things I have had for cloning repo and also commit and push changes in local to the GitHub.


########################################################################
1. To clone another's github repo
a Create an empty repo (without Readme.md, No l;icexense no .gitignore)
b. Get the repo URL https://github.com/spalfonsos/TabDPT-training-HPC-tutorial.git
c.  Mirror the desired repo
d. git clone --mirror https://github.com/layer6ai-labs/TabDPT-training.git
This creates the folder TabDPT-training.git
e. cd TabDPT-training.git
f. git remote set-url origin https://github.com/spalfonsosTabDPT-training-HPC-tutorial.git
g. git push --mirror This will copy the branches of the desire repo to the one created.

Then in the desired folder in the local clone the new repo created in my github
git clone https://github.com/YOUR_USERNAME/TabDPT-training-HPC-tutorial.git
cd TabDPT-training-HPC-tutorial
For being able to commit and push changes we need to do 
git config --global user.name "spalfonsos"
git config --global user.email "salfonso6@uwo.ca"
And in the terminal you need to be in the repo folder path
git config --local user.name "spalfonsos"
git config --local user.email "salfonso@uwo.ca"
And then modify, commit and pull changes in the source section!
########################################################################


