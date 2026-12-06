## Lilit Muradyan Karapeti

### From Session 5

#### 1. `git status` fails after moving to the parent folder
- **What happened:** I ran `cd ..` and then `git status`, expecting to see the repository status, but got `fatal: not a git repository (or any of the parent directories): .git`.
- **My guess:** I stepped outside the `bughunt` repository folder into its parent directory.
- **How I checked:** I ran `pwd` and saw I was in the parent folder instead of `bughunt`.
- **The fix:** `cd bughunt`
- **Did it work?** Yes. `git status` works again.

#### 2. `cat tolmaa.txt` says "No such file or directory"
- **What happened:** I ran `cat tolmaa.txt` to show the tolma recipe, and got `cat: tolmaa.txt: No such file or directory`.
- **My guess:** The filename has a typo (`tolmaa.txt` instead of `tolma.txt`).
- **How I checked:** I ran `ls` and saw the actual file is named `tolma.txt`.
- **The fix:** `cat tolma.txt`
- **Did it work?** Yes. It displayed the tolma recipe.

#### 3. `git commit` says "nothing added to commit" for `lavash.txt`
- **What happened:** I created `lavash.txt` and ran `git commit -m "Add lavash"`, expecting it to be committed, but Git said `Untracked files: lavash.txt - nothing added to commit but untracked files present`.
- **My guess:** I forgot to stage the new file with `git add` before committing.
- **How I checked:** I ran `git status` and saw `lavash.txt` listed under untracked files.
- **The fix:** `git add lavash.txt` followed by `git commit -m "Add lavash"`
- **Did it work?** Yes. `lavash.txt` was committed cleanly.

#### 4. `git switch desert` fails to switch branch
- **What happened:** I ran `git switch desert` to get onto a branch called `dessert`, and got `fatal: invalid reference: desert`.
- **My guess:** Either the branch name is misspelled (`desert` instead of `dessert`) or the branch has not been created yet.
- **How I checked:** I ran `git branch -a` and saw the branch `dessert` did not exist.
- **The fix:** `git switch -c dessert`
- **Did it work?** Yes. It created and switched to the `dessert` branch.

#### 5. Python `NameError: name 'totl' is not defined`
- **What happened:** Running `average.py` failed on line 3 (`print("Average:", totl / len(grades))`) with `NameError: name 'totl' is not defined. Did you mean: 'total'?`.
- **My guess:** There is a spelling mistake in the variable name on line 3 (`totl` instead of `total`).
- **How I checked:** I compared line 2 (`total = sum(grades)`) with line 3 (`totl`).
- **The fix:** Changed `totl` to `total` on line 3.
- **Did it work?** Yes. It printed the correct average.

#### 6. Python prints `Total: 500500500` instead of `1500`
- **What happened:** Running the script printed `Total: 500500500` with no error message, instead of the expected `Total: 1500`.
- **My guess:** `price = "500"` is a string, so `price * 3` repeats the string three times instead of multiplying numbers.
- **How I checked:** I looked at line 1 and saw quotes around `"500"`, making it a `str` instead of an `int`.
- **The fix:** Removed the quotes on line 1 (`price = 500`) or converted it with `int(price) * 3`.
- **Did it work?** Yes. It printed `Total: 1500`.

#### 7. Python `FileNotFoundError` for `recipe.txt`
- **What happened:** Running `read.py` failed on line 1 (`with open("recipe.txt") as f:`) with `FileNotFoundError: [Errno 2] No such file or directory: 'recipe.txt'`.
- **My guess:** The file in the folder is named `recipes.txt` (plural), not `recipe.txt`.
- **How I checked:** I checked the files in the directory (`ls`) and confirmed the file is `recipes.txt`.
- **The fix:** Changed `"recipe.txt"` to `"recipes.txt"` on line 1.
- **Did it work?** Yes. Python opened and printed the file contents.

#### 8. Python `IndexError: list index out of range`
- **What happened:** Running the script failed on line 2 (`print(days[3])`) with `IndexError: list index out of range`.
- **My guess:** The list `days = ["Mon", "Tue", "Wed"]` only has 3 items, and Python indexing starts at `0` (indices `0`, `1`, `2`), so index `3` does not exist.
- **How I checked:** I counted the elements in `days` (`len(days)` is 3, so the last valid index is `2`).
- **The fix:** Changed `days[3]` to `days[2]` (to print `"Wed"`).
- **Did it work?** Yes. It printed `"Wed"` without errors.

### From my own work
#### 1. `git push` failed because the new branch had no upstream set
- **When and where:** Pushing my new branch from VS Code terminal at home while working on a GitHub repository.
- **What happened:** I created a new branch locally and ran `git push`, expecting it to upload my branch to GitHub. Instead, Git gave `fatal: The current branch has no upstream branch`.
- **My guess:** GitHub didn't know which remote branch to connect my local branch to because it was newly created.
- **How I checked:** I read the error message and ran `git branch -vv` to see that no remote tracking branch was linked.
- **The fix:** `git push -u origin my-branch-name`
- **Did it work?** Yes. The branch was pushed to GitHub and linked to `origin`.

### Treasury Map

1. **What does the program do?** It reads a recipe with ingredient amounts, scales (adjusts) the ingredient amounts for a different number of people, and saves the scaled result to a file[cite: 17].
2. **Which file does it read?** `tolma.txt` (`RECIPE_FILE = "tolma.txt"`)[cite: 17].
3. **Which file does it create?** `tolma_for_6.txt` (`OUTPUT_FILE = "tolma_for_6.txt"`)[cite: 17].
4. **The original recipe is for how many people?** 4 people[cite: 17].
5. **What would you change to cook for 10 people?** Change `PEOPLE = 6` to `PEOPLE = 10` (and optionally `OUTPUT_FILE` to `"tolma_for_10.txt"`)[cite: 17].
6. **What happens if `tolma.txt` is missing?** Python raises a `FileNotFoundError` (`No such file or directory: 'tolma.txt'`) and stops before creating the output file[cite: 17].