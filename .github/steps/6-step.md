## Step 6: Introduction to Collaboration

Nice work! You've mastered local Git operations and our game is now safe to experiment developing new features! 🎉

But.. the really fun development happens in teams, not alone. That is another exercise, but let's start exploring the topic.

### 📖 Theory: Git Collaboration Concepts

Since branches provide powerful parallelism to work on different features independently, a natural extension is to enable multiple people to work in parallel.

At the beginning, we mentioned Git is a "distributed" version control system, this means it can share changes with other copies of the same repository!

### What does collaboration look like?

Here is a typical workflow:

1. Copy a repository to your local machine (called **cloning**).
1. Create branches and develop new features.
1. Publish your changes to a remote repository, somewhere others can also access (called **pushing**).
1. Other developers can download your changes from the remote repository (called **pulling**). After review, the changes can be merged into the project's `main` branch.
1. Additionally, you might proactively ask another developer to integrate your changes into their copy (called a **pull request**).

### Git and GitHub: how they fit together

Think of Git as a save-history tool on your computer: it records snapshots of your project. GitHub is a website where you can store a copy of that project online and work with other people. You can use Git without GitHub, but GitHub uses Git to help people share and review changes.

Here is one example of how you might add a feature with a team:

1. **Get the project**. Usually, clone it once to make a copy on your computer. In this exercise, your Codespace has already done this for you.

   ```bash
   git clone https://github.com/your-name/your-project.git
   cd your-project
   ```

1. **Work separately**. Make a branch so your change stays separate from the project's `main` branch.

   ```bash
   git switch -c add-a-feature
   ```

1. **Save your work with Git**. Edit and save a file, then check what changed, stage that file, and commit it.

   ```bash
   git status
   git add README.md
   git commit -m "Describe the change"
   ```

1. **Share your branch on GitHub** by pushing it. Here, `origin` is Git's usual nickname for the GitHub copy of the project.

   ```bash
   git push -u origin add-a-feature
   ```

1. **Ask for feedback**. On GitHub, open the project and choose **Compare & pull request** for your branch. A pull request (often shortened to **PR**) is a proposal to merge your changes; it is not the same as the `git pull` command. Teammates can review the changes and leave comments before anyone merges them.

1. **Bring the approved change into `main`** by merging the PR on GitHub. To update your own computer afterward, switch to `main` and pull the latest changes:

   ```bash
   git switch main
   git pull origin main
   ```

In short: **commit** saves a snapshot in your local Git history, **push** shares commits on GitHub, a **pull request** asks people to review and merge a change, and **pull** downloads updates from GitHub.

### ⌨️ Activity: Quick Review

Answer one quick question for Mona, and she will share the final review! 🎉

**What is your favorite feature of Git?**

- [ ] It's free and open source. 😍
- [ ] I don't need internet to use it. 🛜
- [ ] I can use it with any operating system. 🍎🪟🐧
- [ ] The detailed history (if I write good messages). ✨
- [ ] That I might never write `final_really.zip` ever again! 😎
