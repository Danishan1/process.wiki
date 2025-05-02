Here's a structured **question-based revision list** for Git & GitHub based on the timestamps and topics you've shared. These questions are designed to reinforce understanding and encourage practical recall of concepts:

---

### **Introduction & Setup**
1. How can you verify if Git is installed on your system?
2. What command do you use to check the version of Git installed?
3. Why is it important to set your personal info (name and email) in Git?
4. How do you configure your Git username and email globally?

---

### **Basic Git Workflow**
5. What does `git init` do, and when should you use it?
6. What does the `git status` command show?
7. How do you add files to the staging area in Git?
8. What does `git commit` do and what should a commit message contain?
9. How do you view your Git commit history using `git log`?
10. How is `git diff` useful during the development process?

---

### **Undoing Changes**
11. What is the difference between `git reset` and `git revert`?
12. In what scenarios should you use `git reset --soft`, `--mixed`, or `--hard`?
13. How does `git revert` maintain project history?
14. What are the consequences of using `git reset` on a public branch?

---

### **Branching & Merging**
15. What is the purpose of creating branches in Git?
16. How do you create and switch to a new branch?
17. What does merging do in Git?
18. What is a fast-forward merge and when does it occur?
19. How can merge conflicts occur, and how can they be resolved?
20. What’s the difference between `git merge` and `git rebase`?
21. How can `git cherry-pick` be used to pick specific commits?

---

### **Working with Remote Repositories**
22. What is the purpose of a remote repository in Git?
23. How do you add a remote repository using `git remote add`?
24. What is the difference between `git push` and `git pull`?
25. How does `git fetch` differ from `git pull`?
26. When should you use `git fetch` instead of `git pull`?
27. What is the significance of `origin` in remote commands?
28. How do you clone a remote repository?

---

### **Advanced Scenarios & Tools**
29. What is `git stash`, and when is it helpful?
30. How do you store and later reapply stashed changes?
31. What is `.gitignore`, and how does it help in version control?
32. How can `.gitignore` be used to exclude sensitive or unnecessary files?

---

### **Practical Application & Review**
33. Can you describe a real-world scenario where multiple Git commands must be used together?
34. How would you recover from an accidental commit to the wrong branch?
35. What are the benefits of using platforms like GitHub or GitLab?
36. How do you manage collaboration using branches and pull requests?

---


### **Verification & Configuration**
1. What command checks the currently set global username and email in Git?
2. How do you set Git configuration locally for a single repository?
3. How can you list all Git configuration settings in use?

---

### **Understanding the Git Lifecycle**
4. What are the three main areas of a Git project (Working Directory, Staging Area, Repository)?
5. What is the difference between tracked and untracked files?
6. What is the role of the staging area in Git?
7. What happens if you `git add` a file that is already staged?

---

### **Commits & Logs**
8. How can you amend the last commit without changing its message?
9. What’s the purpose of `git log --oneline --graph --all`?
10. How can you search a specific word or author in commit logs?
11. How do you see changes introduced by a specific commit?

---

### **Undoing Mistakes**
12. What does `git checkout -- <filename>` do?
13. What are the risks of using `git reset --hard`?
14. How does `git reflog` help in recovering lost commits?
15. How do you undo a commit after pushing to a remote repository?

---

### **Branches Deep Dive**
16. How can you list all local and remote branches?
17. What does `HEAD` refer to in Git?
18. What does `git branch -d` vs `git branch -D` do?
19. How can you rename a branch locally and remotely?

---

### **Merging and Conflict Resolution**
20. What causes a merge conflict?
21. How can you manually resolve a merge conflict?
22. How do you abort a merge if something goes wrong?
23. What is a recursive merge strategy?

---

### **Cherry-Picking and Advanced Tools**
24. How do you cherry-pick multiple commits at once?
25. What are common use cases of cherry-picking in collaborative workflows?
26. Can cherry-picking create conflicts? How do you resolve them?

---

### **Working with Remotes**
27. How do you remove a remote repository?
28. How can you rename a remote?
29. How can you push to a remote branch with a different name?
30. What is the difference between `origin/main` and `main`?

---

### **Cloning, Fetching, Pulling**
31. What does `git clone --depth=1` do?
32. How does shallow cloning differ from a full clone?
33. What are the effects of using `git pull --rebase` instead of `git pull`?

---

### **Stash, Tags, and Ignore**
34. How do you apply only specific changes from the stash?
35. What is the purpose of `git stash pop` vs `git stash apply`?
36. How do you create and push Git tags?
37. What’s the difference between lightweight and annotated tags?
38. How do you ignore files already committed?

---

### **Assignments & Practice-Oriented**
39. Can you simulate a small project with at least 2 branches and merge them with/without conflict?
40. Can you demonstrate reverting a change that was pushed to `main` by mistake?
41. What strategy would you follow if you have to collaborate with 4 developers on one project?

---

### **Critical Thinking & Best Practices**
42. Why should commit messages be descriptive and consistent?
43. Why is it a bad practice to commit large files or secrets?
44. How does Git help ensure a smooth collaboration in large teams?
45. Why is branching essential for safe development?

---