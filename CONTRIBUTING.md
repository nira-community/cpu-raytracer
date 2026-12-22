# Contributing

Anyone can contribute their own ray tracer. All you need is a GitHub account, Git installed, and a programming language you're comfortable with or want to learn.

The examples below use the GitHub username `alice` and the language `rust`. Replace both with your own username and language.

## 1. Fork and clone the repository

Click **Fork** on GitHub to create a copy of this repository under your account. Open a terminal and run the following commands.

```bash
git clone https://github.com/alice/cpu-raytracer.git
cd cpu-raytracer
git remote add upstream https://github.com/nira-community/cpu-raytracer.git
```

`origin` is your fork, and `upstream` is the original repository. You'll use them to share your changes and get updates.

## 2. Create your branch and folder

```bash
git checkout -b alice/rust
mkdir implementations/alice-rust
```

Use `<username>/<language>` for your branch and `implementations/<username>-<language>/` for your folder.

Start with the first book and write your code inside that folder. Organize your files however you like. Include the following in your `README.md`.

- Your programming language and version.
- Instructions to build and run your ray tracer.
- A small sample rendered image.

## 3. Save and push your changes

As you work through the books, commit your progress and push it to your fork.

```bash
git add implementations/alice-rust
git commit -m "alice-rust: add chapter 2 image output"
git push -u origin alice/rust
```

For later commits on the same branch, simply run `git push` after committing.

## 4. Open a pull request

A pull request lets the maintainers review your changes and add them to the project.

1. Go to your fork on GitHub and click **Compare & pull request**. If you don't see it, use the **Pull requests** tab to create one.
2. Select `nira-community/cpu-raytracer` and its `main` branch as the destination, with your branch as the source.
3. Give your pull request a clear title, such as `alice-rust: complete anti-aliasing`.
4. Describe what you've completed and include a rendered image if you can.
5. Click **Create pull request** and wait for review.

You can keep pushing changes to your branch while the pull request is open. After it is merged, you can open another pull request for your next milestone.

## 5. Keep your fork up to date

Before starting your next milestone, bring in the latest changes from the original repository.

```bash
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
git checkout alice/rust
git merge main
```

## Guidelines

- Keep your changes in your own implementation folder. Open an issue if you'd like to suggest a change to shared files or someone else's implementation.
- Use a `.gitignore` to leave generated files, build folders, and binaries out of your commits. Small sample renders are welcome.
- Write clear commit messages. Include the chapter number when possible.
- Be kind, ask questions, and help others learn.

If you're unsure how to proceed, open a [GitHub issue](https://github.com/nira-community/cpu-raytracer/issues) or visit the [Nira community website](https://nira-community.github.io/web/).
