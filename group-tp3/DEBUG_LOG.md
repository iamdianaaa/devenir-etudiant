## Meri Mkrtchyan

### From Session 5

### 1. `git status` says "not a git repository"

- **What happened:** I ran `cd ..` and then `git status`. I expected to see my repository status. Instead I got `fatal: not a git repository (or any of the parent directories): .git`
- **My guess:** After `cd ..` I left the `bughunt` folder, and the parent folder has no Git history.
- **How I checked:** I ran `pwd`. It showed the parent folder, not `bughunt`.
- **The fix:** `cd bughunt`
- **Did it work?** Yes. `git status` works again.

### 2. `cat tolmaa.txt` - no such file

- **What happened:** I wanted to show the tolma recipe. Instead I got `cat: tolmaa.txt: No such file or directory`
- **My guess:** I made a typo in the file name (`tolmaa` instead of `tolma`).
- **How I checked:** I ran `ls` and saw that the file is called `tolma.txt`.
- **The fix:** `cat tolma.txt`
- **Did it work?** Yes. The recipe text was printed.

### 3. `git commit` says nothing was added

- **What happened:** I created `lavash.txt` and ran `git commit -m "Add lavash"`. I expected a new commit. Instead Git said there was nothing added to commit (`lavash.txt` was listed as untracked).
- **My guess:** I forgot `git add`, so the file was not staged.
- **How I checked:** I ran `git status`. `lavash.txt` was under "Untracked files".
- **The fix:** `git add lavash.txt`, then `git commit -m "Add lavash"`
- **Did it work?** Yes. The commit was created and `git status` showed a clean working tree.

### 4. `git switch desert` - branch does not exist

- **What happened:** I wanted to get onto a branch called `desert`. Instead I got `fatal: invalid reference: desert`
- **My guess:** The branch does not exist yet, so Git cannot switch to it.
- **How I checked:** I ran `git branch` and saw that only the main branch exists.
- **The fix:** `git switch -c desert` (the `-c` creates the branch)
- **Did it work?** Yes. Git said "Switched to a new branch 'desert'".

### 5. Python `NameError: name 'totl' is not defined`

- **What happened:** The code `print("Average:", totl / len(grades))` crashed with `NameError: name 'totl' is not defined. Did you mean: 'total'?`
- **My guess:** There is a typo in the variable name.
- **How I checked:** I read the error from the bottom: the last line says what is wrong, and the line above says it is line 3. Line 2 defines `total`, not `totl`.
- **The fix:** Change `totl` to `total`.
- **Did it work?** Yes. It prints `Average: 15.0`.

### 6. Python prints `500500500` instead of `1500`

- **What happened:** `price = "500"`, `total = price * 3`. I expected `1500`, but it printed `500500500`. There was no error at all.
- **My guess:** `"500"` is a string (text), not a number, so `* 3` repeats the text.
- **How I checked:** I used `print(type(price))` and it showed `<class 'str'>`.
- **The fix:** Remove the quotes (`price = 500`) or convert it with `int("500")`.
- **Did it work?** Yes. It prints `Total: 1500`.

### 7. Python `FileNotFoundError: recipe.txt`

- **What happened:** `open("recipe.txt")` crashed with `FileNotFoundError: [Errno 2] No such file or directory: 'recipe.txt'`
- **My guess:** The file name in the code is wrong.
- **How I checked:** The task says the folder contains `recipes.txt` and `read.py`. So the file is `recipes.txt` (with an "s"), not `recipe.txt`.
- **The fix:** Change the code to `open("recipes.txt")`.
- **Did it work?** Yes. The file content is printed.

### 8. Python `IndexError: list index out of range`

- **What happened:** `days = ["Mon", "Tue", "Wed"]` and `print(days[3])` crashed with `IndexError: list index out of range`
- **My guess:** The list has only 3 items, and I asked for the 4th one.
- **How I checked:** Python starts counting at 0, so the valid indexes are 0, 1 and 2. `len(days)` is 3, so index 3 does not exist.
- **The fix:** Use `days[2]` to get `"Wed"` (or `days[-1]` for the last item).
- **Did it work?** Yes. It prints `Wed`.

### 9. My own problem: `Fork` failed with "An unexpected error occurred"

- **What happened:** I wanted to add my file to the course repository from my phone. GitHub said "You need to fork this repository to propose changes". When I pressed "Fork this repository", I got "An unexpected error occurred. Please try again."
- **My guess:** The fork button on that page had a temporary problem, or the in-app browser did not work well.
- **How I checked:** I went back to the main page of the repository and opened the small arrow next to the "Fork" button, which opened the "Create a new fork" form.
- **The fix:** I created the fork from the "Create a new fork" form with "Create fork".
- **Did it work?** Yes. My fork was created and I could add my file there.

### Treasure Map: answers

1. **What does the program do?** It reads a recipe (ingredient names and amounts) from a file, multiplies every amount to fit a different number of people, and saves the new recipe to another file.
2. **Which file does it read?** `tolma.txt`
3. **Which file does it create?** `tolma_for_6.txt`
4. **The original recipe is for how many people?** 4 people (see the comment `# the original recipe is for 4 people` and `PEOPLE / 4`).
5. **What would you change to cook for 10 people?** Change `PEOPLE = 6` to `PEOPLE = 10` (the output file name should also be changed to `tolma_for_10.txt`).
6. **What happens if `tolma.txt` is missing?** The program crashes with `FileNotFoundError` when it tries to read the file, and `tolma_for_6.txt` is not created.
