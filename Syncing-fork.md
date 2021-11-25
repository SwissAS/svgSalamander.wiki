Reminder steps on how to sync forked repo with upstream repo

after cloning the repo

    > git clone https://github.com/SwissAS/svgSalamander.git

add upstream link

    > cd .\svgSalamander\
    > git remote add upstream https://github.com/blackears/svgSalamander.git
    > git remote -v
    origin  https://github.com/SwissAS/svgSalamander.git (fetch)
    origin  https://github.com/SwissAS/svgSalamander.git (push)
    upstream        https://github.com/blackears/svgSalamander.git (fetch)
    upstream        https://github.com/blackears/svgSalamander.git (push)

then, download objects and refs from upstream repo

    > git fetch upstream

now, incorporates changes from the named commits (since the time their histories diverged from the current branch) into the current branch.

    > git merge upstream/master

resolve conflicts if any...

