## Manuk Simonyan

### From Session 5

#### 1. `git status` fails with "not a git repository"
- **What happened:** Inside my `myproject` folder, I ran `cd ..` and then `git status`, and Git returned `fatal: not a git repository (or any of the parent directories): .git`.
- **My guess:** Moving up one directory took me out of the Git-tracked folder.
- **How I checked:** I ran `pwd` and saw I was in the parent directory instead of `myproject`.
- **The fix:** Moved back into the repository with `cd myproject`.
- **Did it work?** Yes, `git status` worked again.

#### 2. `cat khorovatss.txt` returns "No such file or directory"
- **What happened:** I tried to view the file using `cat khorovatss.txt`, but got `cat: khorovatss.txt: No such file or directory`.
- **My guess:** There is an extra letter in the filename.
- **How I checked:** I ran `ls` and saw the actual file is named `khorovats.txt` (with one `s`).
- **The fix:** Ran `cat khorovats.txt`.
- **Did it work?** Yes, it printed the contents of `khorovats.txt`.

#### 3. `matnakash.txt` was not included in `git commit`
- **What happened:** I created `matnakash.txt` using `echo "Matnakash: flour, yeast, water" > matnakash.txt` and ran `git commit -m "Add matnakash"`, but Git didn't commit the file.
- **My guess:** I skipped `git add`, so the new file is still untracked.
- **How I checked:** I ran `git status` and saw `matnakash.txt` listed under "Untracked files".
- **The fix:** Ran `git add matnakash.txt` and then `git commit -m "Add matnakash"`.
- **Did it work?** Yes, the file was committed properly.

#### 4. `git switch salad` failed to switch to `salads`
- **What happened:** I ran `git switch salad` to move to the `salads` branch, and got `fatal: invalid reference: salad`.
- **My guess:** The branch name has a typo (`salad` instead of `salads`), and the branch hasn't been created yet.
- **How I checked:** I ran `git branch` and confirmed only `main` existed.
- **The fix:** Created and switched to the branch with `git switch -c salads`.
- **Did it work?** Yes, Git created `salads` and switched to it.

#### 5. `NameError` from a misspelled variable (`sum_scors`)
- **What happened:** Running the script `scores = [14, 19, 17]`, `sum_scores = sum(scores)`, `print("Average:", sum_scors / len(scores))` raised `NameError: name 'sum_scors' is not defined. Did you mean: 'sum_scores'?` on line 3.
- **My guess:** I missed the `e` in `sum_scores` on line 3.
- **How I checked:** I compared line 2 (`sum_scores`) with line 3 (`sum_scors`).
- **The fix:** Updated line 3 to `print("Average:", sum_scores / len(scores))`.
- **Did it work?** Yes, it printed `Average: 16.666666666666668`.

#### 6. `cost * 4` printed `"250250250250"` instead of `1000`
- **What happened:** With `cost = "250"` and `total = cost * 4`, `print("Total:", total)` printed `Total: 250250250250` with no error instead of `Total: 1000`.
- **My guess:** `"250"` is a string because of the quotes, so `* 4` repeats the text four times instead of multiplying numbers.
- **How I checked:** I checked line 1 (`cost = "250"`) and noticed the quotation marks.
- **The fix:** Removed the quotes on line 1 (`cost = 250`).
- **Did it work?** Yes, it now prints `Total: 1000`.

#### 7. `FileNotFoundError` when opening `menu.txt`
- **What happened:** Running `app.py` with `with open("menu.txt") as f:` crashed on line 1 with `FileNotFoundError: [Errno 2] No such file or directory: 'menu.txt'`.
- **My guess:** The filename in the folder is slightly different from `menu.txt`.
- **How I checked:** I checked the folder using `ls` and saw `menus.txt` (plural) alongside `app.py`.
- **The fix:** Changed line 1 to `with open("menus.txt") as f:`.
- **Did it work?** Yes, Python opened `menus.txt` and read its contents.

#### 8. `IndexError` when accessing `months[4]`
- **What happened:** Running `months = ["Jan", "Feb", "Mar", "Apr"]` and `print(months[4])` crashed on line 2 with `IndexError: list index out of range`.
- **My guess:** List indices in Python start at `0`, so a 4-item list only goes from index `0` to `3`.
- **How I checked:** I counted the elements: `"Jan"` (0), `"Feb"` (1), `"Mar"` (2), `"Apr"` (3).
- **The fix:** Changed line 2 to `print(months[3])` to get `"Apr"`.
- **Did it work?** Yes, it printed `Apr` without any error.

### From my own work

#### `git clone` failed with "Permission denied (publickey)"
- **When and where:** Cloning the `devenir-etudiant` repository at home using Git Bash on Windows.
- **What happened:** When I ran `git clone git@github.com:iamdianaaa/devenir-etudiant.git`, Git failed with `git@github.com: Permission denied (publickey). fatal: Could not read from remote repository.`
- **My guess:** My laptop did not have an SSH key linked to my GitHub account.
- **How I checked:** I ran `ls -la ~/.ssh` and saw only `known_hosts` with no `.pub` key file.
- **The fix:** I generated a key with `ssh-keygen -t ed25519`, copied `~/.ssh/id_ed25519.pub`, added it to GitHub under Settings -> SSH and GPG keys, and tested with `ssh -T git@github.com`.
- **Did it work?** Yes. `git clone` succeeded right after.

### Treasury Map Answers (Session 5, Slides 18–19)
1. **What does the program do?** It reads a recipe from a text file, scales the ingredient amounts for a different number of people (currently 6 instead of 4), and saves the scaled recipe to a new text file.
2. **Which file does it read?** `tolma.txt` (`RECIPE_FILE = "tolma.txt"`).
3. **Which file does it create?** `tolma_for_6.txt` (`OUTPUT_FILE = "tolma_for_6.txt"`).
4. **The original recipe is for how many people?** 4 people (indicated by `# the original recipe is for 4 people` and `PEOPLE / 4`).
5. **What would you change to cook for 10 people?** Change `PEOPLE = 6` to `PEOPLE = 10` (and optionally update `OUTPUT_FILE` to `"tolma_for_10.txt"`).
6. **What happens if `tolma.txt` is missing?** Python raises a `FileNotFoundError` when `read_recipe(RECIPE_FILE)` tries to open the file.