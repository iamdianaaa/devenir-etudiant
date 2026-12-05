## Karina Poghosyan

### From Session 5

#### 1. `git status` says "not a git repository"

- **What happened:** I expected to see the status of my `bughunt` repository after running `cd ..` and `git status`. Instead, I got `fatal: not a git repository (or any of the parent directories): .git`.
- **My guess:** I moved out of the project folder into its parent directory, which is not initialized with Git.
- **How I checked:** I ran `pwd` and saw that my current directory was the parent folder instead of `bughunt`.
- **The fix:** `cd bughunt`
- **Did it work?** Yes, running `git status` inside `bughunt` works again.

#### 2. `cat tolmaa.txt` says "No such file or directory"

- **What happened:** I expected to print the tolma recipe in the terminal, but got `cat: tolmaa.txt: No such file or directory`.
- **My guess:** The filename is misspelled with an extra `a` (`tolmaa.txt` instead of `tolma.txt`).
- **How I checked:** I ran `ls` to list all files in the directory and saw the file is named `tolma.txt`.
- **The fix:** `cat tolma.txt`
- **Did it work?** Yes, it displayed `Tolma: grape leaves, rice, meat`.

#### 3. `git commit` says "nothing added to commit"

- **What happened:** After creating `lavash.txt` and running `git commit -m "Add lavash"`, Git did not create a commit and output `Untracked files: lavash.txt — nothing added to commit but untracked files present`.
- **My guess:** I forgot to stage the new file with `git add` before committing.
- **How I checked:** I ran `git status` and saw `lavash.txt` listed in red under untracked files.
- **The fix:** `git add lavash.txt` followed by `git commit -m "Add lavash"`
- **Did it work?** Yes, `lavash.txt` was staged and committed successfully.

#### 4. `git switch desert` fails with "invalid reference: desert"

- **What happened:** I tried to switch to a branch named `dessert` using `git switch desert`, and got `fatal: invalid reference: desert`.
- **My guess:** Two issues: I misspelled `dessert` as `desert`, and the `dessert` branch does not exist yet so it needs the `-c` flag to be created.
- **How I checked:** I ran `git branch` and saw only `main` existed.
- **The fix:** `git switch -c dessert`
- **Did it work?** Yes, it created the new `dessert` branch and switched to it.

#### 5. Python `NameError: name 'totl' is not defined`

- **What happened:** When running the average calculation script, line 3 threw `NameError: name 'totl' is not defined. Did you mean: 'total'?`.
- **My guess:** There is a typo in the variable name `totl` on line 3; it was defined as `total` on line 2.
- **How I checked:** I inspected line 2 (`total = sum(grades)`) and compared it with line 3 (`print("Average:", totl / len(grades))`).
- **The fix:** Changed `totl` to `total` on line 3: `print("Average:", total / len(grades))`
- **Did it work?** Yes, it printed `Average: 15.0`.

#### 6. Python string multiplication prints `500500500` instead of `1500`

- **What happened:** The script ran without an error, but printed `Total: 500500500` instead of `Total: 1500`.
- **My guess:** `price` was assigned as a string (`"500"`) instead of an integer (`500`), so `* 3` repeated the string three times instead of multiplying numbers.
- **How I checked:** I checked line 1 (`price = "500"`) and saw quotation marks around `500`.
- **The fix:** Removed the quotes on line 1 so it is an integer: `price = 500`
- **Did it work?** Yes, it printed `Total: 1500`.

#### 7. Python `FileNotFoundError` for `recipe.txt`

- **What happened:** Line 1 threw `FileNotFoundError: [Errno 2] No such file or directory: 'recipe.txt'`.
- **My guess:** The actual file in the folder is named `recipes.txt` (plural), not `recipe.txt`.
- **How I checked:** I checked the files in the directory and confirmed the filename is `recipes.txt`.
- **The fix:** Changed the filename on line 1 to `with open("recipes.txt") as f:`
- **Did it work?** Yes, the file opened and printed its contents without errors.

#### 8. Python `IndexError: list index out of range`

- **What happened:** Line 2 (`print(days[3])`) threw `IndexError: list index out of range` for `days = ["Mon", "Tue", "Wed"]`.
- **My guess:** Python lists are zero-indexed, so a 3-element list only has indices `0`, `1`, and `2`; index `3` does not exist.
- **How I checked:** I counted the elements in `days`: `"Mon"` is at `0`, `"Tue"` is at `1`, and `"Wed"` is at `2`.
- **The fix:** Changed `days[3]` to `days[2]` (to print `"Wed"`) on line 2.
- **Did it work?** Yes, it printed `Wed` without an error.

### Real Problem from My Experience

#### 9. `git clone` over SSH failed with `Permission denied (publickey)`

- **What happened:** When I ran `git clone git@github.com:iamdianaaa/devenir-etudiant.git` in Terminal, I confirmed the host authenticity (`yes`), and then got `git@github.com: Permission denied (publickey). fatal: Could not read from remote repository.`
- **My guess:** My MacBook does not have an SSH key configured and linked to my GitHub account yet.
- **How I checked:** I verified that SSH authentication was failing because no public key was registered on GitHub for this machine.
- **The fix:** Cloned the repository using the HTTPS URL instead: `git clone https://github.com/iamdianaaa/devenir-etudiant.git`
- **Did it work?** Yes, the repository cloned successfully onto my Desktop.

### Treasury Map Answers

1. **What does the program do?**
   It reads a recipe from a text file, scales the ingredient quantities proportionally for a target number of people (from 4 people to 6 people), and writes the updated recipe dictionary to a new output file.
2. **Which file does it read?**
   It reads `tolma.txt` (defined in `RECIPE_FILE`).
3. **Which file does it create?**
   It creates `tolma_for_6.txt` (defined in `OUTPUT_FILE`).
4. **The original recipe is for how many people?**
   The original recipe is for **4** people (indicated by the comment `# the original recipe is for 4 people` and dividing `PEOPLE / 4`).
5. **What would you change to cook for 10 people?**
   Change `PEOPLE = 6` on line 2 to `PEOPLE = 10` (and optionally update `OUTPUT_FILE` to `"tolma_for_10.txt"` so the filename matches).
6. **What happens if `tolma.txt` is missing?**
   Python crashes on line 7 (`open(path)`) and raises a `FileNotFoundError: [Errno 2] No such file or directory: 'tolma.txt'`.