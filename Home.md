MVC Technical Blog for Azure debugging and knowledge!

## Random Notes

### Git Commands
  - Display commit history in graphical form with this command ```git log --graph --decorate --oneline```
![image](https://user-images.githubusercontent.com/86573387/188338488-7948eac5-a3eb-4e52-9fe3-1f02a1960e7c.png)

  - Delete local and remote branches using these commands
```
// delete branch locally
git branch -d localBranchName

// delete branch remotely
git push origin --delete remoteBranchName
```

  - Merging changes in branch to master branch using these steps
    - In the **Windows Command Prompt** *checkout* the non-master branch intended for merging onto the **master** branch. *In this case we are using ```devBranch``` as the development branch*
    - The goal of using this method of utilizing the **rebase** option is ensure a clean **master** branch git history. *Exampled above using the command ```git log --graph --decorate --oneline```*
      - ```git checkout devBranch```
      - ```git rebase master```
      - ```git checkout master```
      - ```git merge devBranch```

### Git Software
  - Great software for visualizing the **Git Process** along with commit history and created branches
    - https://github.com/gitextensions/gitextensions
      ![image](https://user-images.githubusercontent.com/86573387/188340401-ccca7370-88f5-4a8d-913b-5cdb24eddb20.png)
