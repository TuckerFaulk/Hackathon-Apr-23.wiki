Below are the basic steps for forking and setting up the project. These steps and explanations are taken from [auxfuse](https://github.com/auxfuse)'s excellent document that was created for Hacktoberfest 2022. The original can be found [here](https://github.com/auxfuse/hackathon-git-labs/blob/main/basic.md). Minor edits have been made to customise the instructions for this project.


***

1. Forking

- Fork the repo. Super simple here, go to [the repo](https://github.com/TuckerFaulk/Hackathon-Apr-23), and click on the "Fork" button in the top right of the screen. The window should then refresh, and you should be redirected to your newly created Fork of the project.

    🍴 <-- So what is a fork? It's a copy of the original repository. But one that you own. Any changes you make to the project in the fork won't affect the original. To affect the original, continue following the steps below to make a Pull Request! 😉 [Learn more about Forks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-forks)

- Go to your preferred IDE/Editor and clone the Forked repo.
    - Go to the forked repository in Github. This can be found in your account, under "repositories".
    - Hit the green "Code" button, and then click on "HTTPS" and copy the link.

    
 - In your IDE/Editor, open a terminal/command line, and enter the following: `git clone {insert copied url here}` and hit "Enter" on your keyboard.
    - The Forked repository will now clone to your preferred development method.
        - If you are using Gitpod, you do not need to do these steps. Instead, you can go to the forked repository and click on the green "Gitpod" Extension button to open the project for editing.

- Your project should already be opened in your preferred IDE/Editor at this point, but just in case. Open your IDE/Editor, and then open the project. 😀
- Before doing any code, let's open a terminal/command line.
- Set the upstream by running this command `git remote add upstream https://github.com/TuckerFaulk/Hackathon-Apr-23.git`, in your opened terminal/command line.
    - We can then check to ensure that the remote has been added correctly by running `git remote -v` in the terminal. And you should get this type of response.
    ```
    $ git remote -v
    origin    https://github.com/YOUR_USERNAME/Hackathon-Apr-23.git (fetch)
    origin    https://github.com/YOUR_USERNAME/Hackathon-Apr-23.git (push)
    upstream  https://github.com/TuckerFaulk/Hackathon-Apr-23.git (fetch)
    upstream  https://github.com/TuckerFaulk/Hackathon-Apr-23.git (push)
    ```

    The _"origin"_ in the above snapshot is your Forked repository. The _"upstream"_ is the link we just set so that our newly Forked repository can _**see**_ the original repository and vice-versa. Lots of thought here, and it does take a bit of getting used to! So stick with it. 🤔💭 Basically all we are doing here, is setting up the relationship between the original repository and the fork. 🤝 Without this step, we can't make a Pull Request.

    **N.B**: If you are using Gitpod, and you open the forked repository using Gitpod this step will be done for you by default. But make sure to double check using the `git remote -v` command. 😀

- Our last step before we jump into the project is to Create a branch.
    - A branch is another layer of security for us to lean on. It's a diverging path from the main branch that exists by default in every repository. [Learn more about Branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches)
    - Inside your terminal/command line in your IDE/Editor, run this command: `git checkout -b branch-name`, replacing the "branch-name" with something more unique to you.
    - This command creates a branch, and automatically moves you into that branch 😁.
    - Lastly, we need to tell Git that this new branch is to be the current **tracked** branch. Back into our terminal, we now run: `git push -u origin branch-name`. 🌿🌳

**_All of the initial git setup is done. All in all, if you follow this to the letter, this is a few minutes of work._ 😅 _Crazy to think of something you do regularly just by muscle memory alone, when viewed in the written word, is quite a lengthy process._ 🤯🧠** 
