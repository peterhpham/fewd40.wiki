##Launch Sublime Text 2 from the Mac OS X Terminal
Follow the instructions at https://gist.github.com/artero/1236170
You can find more (official) details about subl here: http://www.sublimetext.com/docs/2/osx_command_line.html

##Get your Current Git Status
To see you current status, including which branch is checked out, and whether it's up to date with origin, and if you have any uncommitted changes, run:
git status

##Aliases for Common Commands
You can configure aliases in Terminal that function as shorthand for common commands.
	1.	Open your configuration file: sublime ~/.bash_profile
	2.	Add these lines to the bottom of the file. You can add/subtract/modify to customize your aliases. 
	3.	Save and close the file, then re-launch Terminal.

##Clear Out Local Branches
To clear all local branches except master and the one currently checked out, run:
git branch | grep -v "master" | sed 's/^[ *]*//' | sed 's/^/git branch -d /' | bash

##Reset your Local Copy to Origin
git reset --hard origin/[branch name]
If you want to clear out untracked files/folders as well, run:
git clean -fd

##Run a File Size Diff Report
git diff --stat origin/[the branch you want to compare to, often master]..origin/[your branch name]

##Squash Commits
You'll want to do this before creating a pull request.
	1.	If this is the first time you're doing this on this computer, you'll need to set Sublime as your text editor:
	a.	Make sure Sublime is installed: https://www.sublimetext.com/
	b.	Follow the instructions at https://gist.github.com/artero/1236170
	c.	Run git config --global core.editor "sublime -n -w" 
	2.	Do an interactive rebase
	a.	git rebase -i [name of branch, often master]
	i.	You can also rebase to a previous commit in a branch by replacing the branch name above with the SHA of the commit. Use git log to find the SHA of the commit just before any of yours. Copy the SHA, and press q to return.
	b.	This will open the rebase text file in Sublime.
	i.	Replace "pick" in all lines but the first with "f" or "fixup". This will squash each commit into the the first one and use its description for the now single commit. OR 
	ii.	Replace "pick" in all lines but the first with "s" or "squash". This will squash each commit into one and give you the chance in the next step to edit the description for the now single commit.
	1.	Save and close the file.
	2.	Another text file will open. This is where you change the description of the now single commit.
	3.	Replace all lines from the top down to the end of the commit descriptions with a single description that summarizes the now single commit.
	c.	Save and close the file.
	d.	Terminal should now tell you that the rebase was successful.
	3.	Force push the changes: git push -f. The branch's commit history should now show only one commit.

##Rebase Branch
	1.	Check out and pull down from the destination branch (the one you want to rebase to).
	2.	git rebase -i [destination branch]
	3.	Then, remove all but the commit(s) you want to keep.
	4.	Save and close the file.

##Revert Commit to Master (When Done Accidentally)
	1.	git log
	2.	Copy the SHA of your accidental commit.
	3.	q to quit out of the log
	4.	git revert [paste the SHA here]
	5.	git push

##Resources
	•	http://firstaidgit.io/
	•	https://www.atlassian.com/git/tutorials
