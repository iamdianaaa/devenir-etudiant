## Sargis Aghajanyan

### From Session 5

#### 1. Git: not a git repository

- **What happened:** After `cd ..` I ran `git status` and got `fatal: not a git repository (or any of the parent directories): .git`.
- **My guess:** I was outside the repository folder.
- **How I checked:** I looked at the current path. I had left the `bughunt` folder.
- **The fix:** `cd bughunt`
- **Did it work?** Yes. `git status` worked again.

#### 2. Terminal: wrong file name

- **What happened:** `cat tolmaa.txt` showed `No such file or directory`.
- **My guess:** The file name had a typo.
- **How I checked:** I ran `ls` and saw `tolma.txt`.
- **The fix:** `cat tolma.txt`
- **Did it work?** Yes. It showed the tolma recipe.

#### 3. Git: untracked file was not committed

- **What happened:** I created `lavash.txt` and ran `git commit`, but Git said `nothing added to commit but untracked files present`.
- **My guess:** I had not staged the new file.
- **How I checked:** I ran `git status`. `lavash.txt` was under `Untracked files`.
- **The fix:** `git add lavash.txt` and then `git commit -m "Add lavash"`
- **Did it work?** Yes. `lavash.txt` was committed.

#### 4. Git: invalid branch name

- **What happened:** `git switch desert` showed `fatal: invalid reference: desert`.
- **My guess:** The name was misspelled and the `dessert` branch did not exist yet.
- **How I checked:** I ran `git branch` and saw no `desert` or `dessert` branch.
- **The fix:** `git switch -c dessert`
- **Did it work?** Yes. I was on the `dessert` branch.

#### 5. Python: NameError

- **What happened:** Line 3 of `average.py` showed `NameError: name 'totl' is not defined`.
- **My guess:** `total` was misspelled as `totl`.
- **How I checked:** I read the last lines of the error and compared line 3 with line 2.
- **The fix:** I changed `totl` to `total`.
- **Did it work?** Yes. It printed `Average: 15.0`.

#### 6. Python: wrong total without an error

- **What happened:** I expected `Total: 1500`, but it printed `Total: 500500500`.
- **My guess:** `price` was a string, so `* 3` repeated the text.
- **How I checked:** I looked at line 1 and saw quotes around `500`.
- **The fix:** I changed line 2 to `total = int(price) * 3`.
- **Did it work?** Yes. It printed `Total: 1500`.

#### 7. Python: FileNotFoundError

- **What happened:** Line 1 of `read.py` showed `FileNotFoundError: [Errno 2] No such file or directory: 'recipe.txt'`.
- **My guess:** The file name in the code was wrong.
- **How I checked:** I ran `ls` and saw `recipes.txt`.
- **The fix:** I changed `recipe.txt` to `recipes.txt` in the code.
- **Did it work?** Yes. The program printed the file.

#### 8. Python: IndexError

- **What happened:** Line 2 of `days.py` showed `IndexError: list index out of range`.
- **My guess:** There is no item at index 3.
- **How I checked:** I counted the list from 0: the indexes are 0, 1 and 2.
- **The fix:** I changed `days[3]` to `days[2]`.
- **Did it work?** Yes. It printed `Wed`.

### From my own work

#### Copy command failed because of incorrect syntax

- **When and where:** While creating DEBUG_LOG.md in Git Bash.
- **What happened:** I accidentally typed the copy command twice without a space. Git Bash showed `cp: target 'DEBUG_LOG.md' is not a directory`.
- **My guess:** I had written the command incorrectly.
- **How I checked:** I looked at the command and noticed that it was duplicated.
- **The fix:** I ran `cp example.md DEBUG_LOG.md` correctly.
- **Did it work?** Yes. Both files appeared when I ran `ls`.

#### Modify/delete merge conflict

- **When and where:** Pushing my branch for this task.
- **What happened:** `git push` was rejected with `(fetch first)`. After I committed my changes and ran `git pull`, Git showed `CONFLICT (modify/delete)`.
- **My guess:** The file was deleted on GitHub while I had changed it on my computer.
- **How I checked:** I ran `git fetch fork` and `git log --oneline HEAD..fork/user-debug-log`. It showed `Delete group-tp1/DEBUG_LOG.md`.
- **The fix:** I kept my file with `git add group-tp1/DEBUG_LOG.md`, committed, and ran `git push`.
- **Did it work?** Yes. The push succeeded.

### Treasury Map

1. **What does the program do?** It changes the amounts in a recipe for a different number of people (here 6) and saves the result.
2. **Which file does it read?** `tolma.txt`
3. **Which file does it create?** `tolma_for_6.txt`
4. **The original recipe is for how many people?** 4
5. **What would you change to cook for 10 people?** I would set `PEOPLE = 10` and `OUTPUT_FILE = "tolma_for_10.txt"`.
6. **What happens if tolma.txt is missing?** The program stops with `FileNotFoundError` and does not create the output file.
