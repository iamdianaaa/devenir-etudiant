
## Example (delete this section when you start)

### `git status` says "not a git repository"

-   **What happened:** I expected to see my changes. Instead I got `fatal: not a git repository (or any of the parent directories): .git`
-   **My guess:** I am in the wrong folder.
-   **How I checked:** I ran `pwd`. It showed my home folder, not the `bughunt` folder.
-   **The fix:** `cd bughunt`
-   **Did it work?** Yes. `git status` works again.

----------

## [Melani Sargsyan]

Note: I used khapama.txt and gata.txt instead of tolma.txt and lavash.txt, in a new folder called bughunt2.

### From Session 5

#### 1. [`git status` says "not a git repository]

-   **What happened:**After `cd ..`, I ran `git status` and got `fatal: not a git repository (or any of the parent directories): .git`.
-   **My guess:** I left the repository folder.
-   **How I checked:** `pwd` showed `/Users/Miasargsyan` (my home folder), not `bughunt2`.
-   **The fix:** `cd bughunt2`
-   **Did it work?**  Yes. `git status` said "On branch main, nothing to commit, working tree clean".

#### 2. [`cat` says "No such file or directory"]

-   **What happened:** I wanted to show the recipe, but `cat khapamaa.txt` gave `No such file or directory`.
-   **My guess:** The file name is spelled wrong.
-   **How I checked:** `ls` showed the file is called `khapama.txt` (one "a" at the end).
-   **The fix:** `cat khapama.txt`
-   **Did it work?** Yes. It printed "Khapama: pumpkin, rice, dried fruit, honey".

#### 3. [Commit says "nothing added to commit"]

-   **What happened:** I created `gata.txt` and ran `git commit -m "Add gata"`, but Git said `nothing added to commit but untracked files present`.
-   **My guess:** I forgot `git add`.
-   **How I checked:** `git status` showed `gata.txt` in red under "Untracked files".
-   **The fix:** `git add gata.txt`, then `git commit -m "Add gata"`
-   **Did it work?**  Yes. Git showed "1 file changed", and `git log --oneline` showed "Add gata" and "Add khapama".

#### 4. [`git switch desert` says "invalid reference"]

-   **What happened:** I wanted to go to a branch called dessert, but `git switch desert` gave `fatal: invalid reference: desert`.
-   **My guess:** "desert" is misspelled, and maybe the branch does not exist yet.
-   **How I checked:**  `git branch` showed only `main`. `git switch dessert` also gave "invalid reference", so the branch did not exist.
-   **The fix:** `git switch -c dessert` (creates the branch and switches to it)
-   **Did it work?** Yes. `git branch` showed `* dessert`.

#### 5. [Python A: NameError: name 'totl' is not defined]

-   **What happened:** I expected the average of the grades, but got `NameError: name 'totl' is not defined. Did you mean: 'total'?` on line 3.
-   **My guess:** `totl` is a typo for `total`, the variable created on line 2.
-   **How I checked:** I read the traceback from the bottom up. Python pointed at `totl` on line 3 and suggested `total`.
-   **The fix:** Changed `totl` to `total` on line 3.
-   **Did it work?** Yes. It printed `Average: 15.0`.

#### 6. [Python B: Total: 500500500 (no error, wrong result)]

-   **What happened:** I expected `Total: 1500`, but got `Total: 500500500` with no error.
-   **My guess:** `"500"` is in quotes, so it is text (a string). Text * 3 repeats the text 3 times.
-   **How I checked:** `type("500")` showed `<class 'str'>` and `type(500)` showed `<class 'int'>`.
-   **The fix:** Wrote `price = 500` without quotes (another option: `int(price) * 3`).
-   **Did it work?** Yes. It printed `Total: 1500`.

#### 7. [Python C: FileNotFoundError: 'recipe.txt' ]

-   **What happened:** I expected the recipe to print, but got `FileNotFoundError: [Errno 2] No such file or directory: 'recipe.txt'` on line 1.
-   **My guess:** The file name in the code does not match the real file.
-   **How I checked:** `ls` showed the file is called `recipes.txt` (with an "s"), but the code opens `recipe.txt`.
-   **The fix:** Changed the code to `open("recipes.txt")`.
-   **Did it work?** Yes. It printed the recipe.

#### 8. [ Python D: IndexError: list index out of range]

-   **What happened:** I wanted to print a day from the list, but got `IndexError: list index out of range` on line 2.
-   **My guess:** Python counts from 0, so the 3 days are at positions 0, 1 and 2. Position 3 does not exist.
-   **How I checked:** `len(days)` is 3, `days[0]` is "Mon" and `days[2]` is "Wed".
-   **The fix:** `days[3]` to `days[2]` (or `days[-1]` for the last item).
-   **Did it work?** Yes. It printed `Wed`.


### From my own work

####  [SSH asked for a passphrase for an old key]

-  **When and where:** On December 4, 2026, at home on my MacBook, while setting up SSH to clone the devenir-etudiant repository for this assignment.
-   **What happened:** I made a new SSH key (`id_ed25519`) and added it to GitHub. When I ran `ssh -T git@github.com`, it asked `Enter passphrase for key '/Users/Miasargsyan/.ssh/id_rsa'`, an old key that I don't remember a passphrase for.
-   **My guess:** SSH was trying my old key first instead of the new one.
-   **How I checked:** The message named `id_rsa`, but the key I added to GitHub was `id_ed25519`. When I pressed Enter without a passphrase, SSH skipped the old key and connected with the new one.

-   **The fix:** I told SSH to use the new key for GitHub by adding this to the file ~/.ssh/config: Host github.com, IdentityFile ~/.ssh/id_ed25519 and IdentitiesOnly yes.
-   **Did it work?** Yes. GitHub said "Hi SargsyanMelani! You've successfully authenticated", and `git clone` worked.

### Treasure Map answers

1. **What does the program do?** It changes (scales) a recipe for more or fewer people. It reads the tolma recipe for 4 people and makes a new version for 6 people.

2. **Which file does it read?** `tolma.txt` (the `RECIPE_FILE` variable).

3. **Which file does it create?** `tolma_for_6.txt` (the `OUTPUT_FILE` variable).

4. **The original recipe is for how many people?** 4 people (the comment says so, and the program divides by 4: `PEOPLE / 4`).

5. **What would you change to cook for 10 people?** Change `PEOPLE = 6` to `PEOPLE = 10`. I would also rename `OUTPUT_FILE` to `"tolma_for_10.txt"` so the file name is correct.

6. **What happens if tolma.txt is missing?** The program crashes when it tries to open the file, with `FileNotFoundError: [Errno 2] No such file or directory: 'tolma.txt'` (same kind of error as Python bug C). No output file is created.
