Armen Sardaryan


From Session 5


1. Git: git status says "not a git repository"

• What happened: I expected git status to show the changes in my repository, but Git displayed: fatal: not a git repository (or any of the parent directories): .git.
• My guess: I was in the parent folder instead of inside the bughunt repository because cd .. had moved me one folder up.
• How I checked: I ran pwd to check my current directory and ls -a to confirm that the .git folder was inside bughunt.
• The fix: cd bughunt
• Did it work? Yes. git status worked again and displayed the repository status.

2. Terminal: cat tolmaa.txt cannot find the file

• What happened: I wanted to display the Tolma recipe, but the terminal reported No such file or directory.
• My guess: I had typed the filename incorrectly with an extra a (tolmaa.txt instead of tolma.txt).
• How I checked: I ran ls to list the files in the directory and verified the exact spelling of the file.
• The fix: cat tolma.txt
• Did it work? Yes. The recipe was displayed in the terminal.

3. Git: git commit fails to commit lavash.txt

• What happened: I created lavash.txt and ran git commit, but Git displayed nothing added to commit because the new file was not staged.
• My guess: I forgot to add the file to the staging area before committing.
• How I checked: I ran git status and saw lavash.txt listed under untracked files.
• The fix: git add lavash.txt then git commit -m "Add lavash"
• Did it work? Yes. git status confirmed a clean working tree and the commit was created.

4. Git: git switch desert cannot find the branch

• What happened: I tried to switch to a branch named desert, but Git displayed fatal: invalid reference: desert.
• My guess: The branch name was misspelled (desert instead of dessert), or the branch did not exist yet locally.
• How I checked: I ran git branch to list the existing local branches and saw only main.
• The fix: git switch -c dessert
• Did it work? Yes. Git created and switched to the dessert branch.

5. Python Station A: NameError: name 'totl' is not defined

• What happened: The program tried to calculate the average grade, but crashed on line 3 with NameError: name 'totl' is not defined.
• My guess: The variable name was misspelled in the calculation/print statement (totl instead of total).
• How I checked: I read the traceback from the bottom and compared line 3 with the variable defined on line 2 (total = sum(grades)).
• The fix: Changed totl to total on line 3 (print("Average:", total / len(grades))).
• Did it work? Yes. The program calculated and printed the average grade.

6. Python Station B: The program prints 500500500 instead of 1500

• What happened: The program printed 500500500, although I expected the total to be 1500.
• My guess: The value of price was stored as a string ("500"), so multiplying by 3 repeated the text instead of doing math.
• How I checked: I inspected line 1 (price = "500") and saw quotation marks making it a str type instead of int.
• The fix: Removed the quotes (price = 500) so it is stored as an integer.
• Did it work? Yes. The program now prints Total: 1500.

7. Python Station C: FileNotFoundError when opening recipe.txt

• What happened: Python crashed on line 1 with FileNotFoundError: 'recipe.txt' when trying to open the file.
• My guess: The filename in the code had a typo (singular recipe.txt instead of plural recipes.txt).
• How I checked: I checked the folder contents and saw the actual file was named recipes.txt.
• The fix: Updated the filename in the code from "recipe.txt" to "recipes.txt".
• Did it work? Yes. The program opened and read the file without errors.

8. Python Station D: IndexError: list index out of range

• What happened: The program crashed with IndexError: list index out of range when trying to print days[3].
• My guess: The list only has three elements, and Python uses 0-based indexing, so index 3 does not exist.
• How I checked: I checked the list definition and counted the indexes starting from 0 (0 = "Mon", 1 = "Tue", 2 = "Wed").
• The fix: Changed days[3] to days[2] on line 2.
• Did it work? Yes. The program printed "Wed".

From my own work


Git: git push rejected (fetch first)

• When and where: Pushing my local commits to main from home.
• What happened: I ran git push, and Git rejected the update with ! [rejected] main -> main (fetch first).
• My guess: Remote commits were pushed to origin/main that I did not have in my local repository yet.
• How I checked: I ran git fetch and git status, which showed that my local main branch was behind origin/main.
• The fix: Ran git pull to merge the remote changes into my local branch, then ran git push.
• Did it work? Yes. My local repository synced with remote and git push succeeded.
