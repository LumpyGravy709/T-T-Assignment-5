Practice repository for this chapter. In Lecture 11 we build a practice repository called branch-demo together and use it for the branching, pull request and merge conflict examples. To set it up yourself:

cd ~
mkdir branch-demo
cd branch-demo
git init
echo "# Branch demo" > README.md
git add README.md
git commit -m "Initial commit"
Then on GitHub create an empty repository called branch-demo (+ → New repository, no README) and connect it:

git remote add origin git@github.com:yourusername/branch-demo.git
git push -u origin main

# Example: make a commit on a branch.

git checkout new-feature
echo "new feature code" > feature.py
git add feature.py
git commit -m "Add new feature code"
