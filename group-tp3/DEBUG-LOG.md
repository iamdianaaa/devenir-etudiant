

----------

## [Asatryan Natali]

### From Session 5

### 1. `git status` says "not a git repository"

-   **What happened:** I expected to see my changes. Instead I got `fatal: not a git repository (or any of the parent directories): .git`
-   **My guess:** I am in the wrong folder.
-   **How I checked:** I ran `pwd`. It showed my home folder, not the `bughunt` folder.
-   **The fix:** `cd bughunt`
-   **Did it work?** Yes. `git status` works again.


#### 2. [cat tolmaa.txt file not found]

-   **What happened:** Expected to print the tolma recipe, but got `cat: tolmaa.txt: No such file or directory`.
-   **My guess:**  There is a typo in the filename (`tolmaa.txt` with two `a`s instead of `tolma.txt`).
-   **How I checked:**  Ran `ls` in the `bughunt` folder and confirmed the file is named `tolma.txt`.
-   **The fix:** Ran `cat tolma.txt`.
-   **Did it work?** Yes, it displayed `Tolma: grape leaves, rice, meat`.

#### 3. [`lavash.txt` was not included in the commit]

-   **What happened:** Created `lavash.txt` and ran `git commit -m "Add lavash"`, but Git did not commit the file
-   **My guess:** I forgot to stage `lavash.txt` using `git add` before committing.
-   **How I checked:** Ran `git status` and saw `lavash.txt` listed under "Untracked files".
-   **The fix:** Ran `git add lavash.txt` and then `git commit -m "Add lavash"`.
-   **Did it work?** Yes, `lavash.txt` was successfully committed to the repository.

#### 4. [`git switch desert` failed to switch to the `dessert` branch]

-   **What happened:** Expected to switch to a branch named `dessert`, but `git switch desert` failed with `fatal: invalid reference: desert`.
-   **My guess:** The branch name was misspelled (`desert` instead of `dessert`), and the branch had not been created yet.
-   **How I checked:** Ran `git branch -a` to list existing branches and confirmed `dessert` did not exist.
-   **The fix:** Ran `git switch -c dessert` to create and switch to the correctly spelled branch.
-   **Did it work?** Yes, Git switched to the new `dessert` branch.

#### 5. [`NameError: name 'totl' is not defined`]

-   **What happened:** Running the script crashed on line 3 with `NameError: name 'totl' is not defined` instead of printing the average grade.
-   **My guess:** The variable `total` was misspelled as `totl` in the `print()` statement on line 3.
-   **How I checked:**Compared  total and totl,and read Python's hint (`Did you mean: 'total'?`).
-   **The fix:**Changed `totl` to `total` on line 3
-   **Did it work?** yes it worked

#### 6. [Unexpected output `Total: 500500500` instead of `1500`]

-   **What happened:** Expected `Total: 1500`, but the code printed `Total: 500500500` (and also had a missing `=` sign in `total price * 3`).
-   **My guess:** price` was defined as a string (`"500"`) instead of an integer, so `* 3` repeated the string three times instead of multiplying numbers.
-   **How I checked:** Checked line 1 and saw quotes around `"500"` (`type(price)` is `str`).
-   **The fix:** Removed the quotes to make `price` an integer (`price = 500`) and fixed the assignment operator (`total = price * 3`).
-   **Did it work?** Yes, it printed `Total: 1500`.

#### 7. [`FileNotFoundError: 'recipe.txt'`]

-   **What happened:** Line 1 raised `FileNotFoundError: [Errno 2] No such file or directory: 'recipe.txt'`.
-   **My guess:** The filename in `open()` is singular (`recipe.txt`), while the actual file in the directory is plural (`recipes.txt`).
-   **How I checked:** Checked the directory contents and saw `recipes.txt` and `read.py`.
-   **The fix:** Updated line 1 to `with open("recipes.txt") as f:`.
-   **Did it work?** Yes, the file opened 

#### 8. [`IndexError: list index out of range`]

-   **What happened:** Line 2 crashed with `IndexError: list index out of range` when trying to print `days[3]`.
-   **My guess:** Python lists use 0-based indexing, so a 3-item list only has indices `0`, `1`, and `2`; index `3` does not exist.
-   **How I checked:** Counted the items in `days = ["Mon", "Tue", "Wed"]` (`len(days)` is 3, max index is 2).
-   **The fix:** Changed `days[3]` to `days[2]` on line 2 to access the last element (`"Wed"`).
-   **Did it work?** Yes, it printed `Wed`.



### From my own work

####  [`chmod -r` failed instead of recursive permissions (`-R`)]

-   **When and where:** (Running terminal commands in my coursework directory at home.)
-   **What happened:** I wanted to apply permissions recursively to a folder using `-R`, but typed lowercase `-r` by mistake and the command failed instead of updating the folder's permissions.
-   **My guess:** I wrote lowercase `-r` instead of uppercase `-R` for the recursive flag.
-   **How I checked:** Ran `chmod --help` to check the valid options and confirmed recursive mode requires uppercase `-R`.
-   **The fix:** Replaced `-r` with `-R` in the `chmod` command.
-   **Did it work?** yes,it worked 

### Treasure Map Answers

1. **What does the program do?** It reads a recipe's ingredients and quantities from a text file, scales the ingredient amounts for a target number of people, and saves the scaled recipe to a new output file.
2. **Which file does it read?** `tolma.txt`
3. **Which file does it create?** `tolma_for_6.txt`
4. **The original recipe is for how many people?** 4 people (indicated by the comment `# the original recipe is for 4 people` and the calculation `PEOPLE / 4`).
5. **What would you change to cook for 10 people?** Change `PEOPLE = 6` to `PEOPLE = 10` (and optionally update `OUTPUT_FILE` to `"tolma_for_10.txt"`).
6. **What happens if `tolma.txt` is missing?** Python raises a `FileNotFoundError` when `open(path)` runs inside `read_recipe()`.
