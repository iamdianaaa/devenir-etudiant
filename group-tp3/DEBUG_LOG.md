## Ani Saribekyan



### git status says "not a git repository"

- What happened: I expected `git status` to show the repository status. Instead I got `fatal: not a git repository (or any of the parent directories): .git`.

- My guess: Running `cd ..` moved me to the parent folder, outside the repository.

- How I checked: I ran `pwd` and saw I was no longer inside the `bughunt` folder.

- Fix: I ran `cd bughunt` and then `git status`.

- Did it work? Yes. `git status` works again.



### cat tolmaa.txt fails to find the file

- What happened: I expected to see the tolma recipe. Instead I got an error that `tolmaa.txt` does not exist.

- My guess: I typed `tolmaa.txt` instead of `tolma.txt`.

- How I checked: I listed the files in the folder (`ls`) and saw `tolma.txt`.

- Fix: I ran `cat tolma.txt`.

- Did it work? Yes. The tolma recipe printed.



### git commit does not include lavash.txt

- What happened: I expected `lavash.txt` to be included in the commit. Instead it was not committed.

- My guess: The new file was untracked and not staged yet.

- How I checked: I ran `git status` and saw `lavash.txt` was not staged.

- Fix: I ran `git add lavash.txt` and then `git commit -m "Add lavash"`.

- Did it work? Yes. `lavash.txt` is now committed.



### git switch desert fails

- What happened: I expected to get onto a branch called `dessert`. Instead `git switch desert` failed.

- My guess: The branch name was misspelled as `desert`, and the branch `dessert` did not exist yet.

- How I checked: I checked the spelling and listed the branches with `git branch`.

- Fix: I ran `git switch -c dessert` to create and switch to the branch.

- Did it work? Yes. I am on the `dessert` branch.



### NameError on line 3 (totl)

- What happened: I expected the program to print the average of `grades`. Instead Python raised `NameError: name 'totl' is not defined. Did you mean: 'total'?` on line 3.

- My guess: The variable was defined as `total` on line 2, but line 3 used `totl`.

- How I checked: I read the traceback from the bottom and checked line 2, where `total` is assigned.

- Fix: I changed `totl` to `total` on line 3.

- Did it work? Yes. The average was calculated without error.



### String repetition instead of multiplication

- What happened: I expected `Total: 1500`. Instead the program printed `Total: 500500500` with no error.

- My guess: `price` is a string (`"500"`), so multiplying by 3 repeats the string three times.

- How I checked: I looked at line 1 (`price = "500"`) and saw the quotes.

- Fix: I converted the price to a number: `total = int(price) * 3`.

- Did it work? Yes. It printed `Total: 1500`.



### FileNotFoundError on line 1 (recipe.txt)

- What happened: I expected `read.py` to open and print the file. Instead line 1 raised `FileNotFoundError: [Errno 2] No such file or directory: 'recipe.txt'`.

- My guess: The filename in `open()` does not match the real file name.

- How I checked: I looked at the folder and saw `recipes.txt`, not `recipe.txt`.

- Fix: I changed `"recipe.txt"` to `"recipes.txt"`.

- Did it work? Yes. The file opened and printed.



### IndexError on line 2 (days[3])

- What happened: I expected a day from `days`. Instead line 2 raised `IndexError: list index out of range`.

- My guess: The list has 3 items with indexes 0, 1, 2, so index 3 does not exist.

- How I checked: I counted the items in `["Mon", "Tue", "Wed"]` and remembered that Python starts counting at 0.

- Fix: I used a valid index, `days[2]`.

- Did it work? Yes. It printed `Wed`.



### Terminal shows nothing after notepad DEBUG_LOG.md
- What happened: I expected to type the next Git command, but the terminal did not respond and showed no new prompt or output.
- My guess: The terminal was waiting because Notepad, opened from Git Bash with `notepad DEBUG_LOG.md`, was still open.
- How I checked: I looked for the Notepad window, found it still open, and saved and closed it.
- Fix: I saved the file (Ctrl+S), closed Notepad, and pressed Enter in Git Bash. The prompt came back.
- Did it work? Yes. `git status` worked and showed `DEBUG_LOG.md` as an untracked file on branch debug-log.


## Treasure Map Answers



1. What does the program do? It reads ingredient amounts from a recipe file, scales them by a factor based on the number of people (PEOPLE / 4), and saves the result to an output file.

2. Which file does it read? `tolma.txt`.

3. Which file does it create? `tolma_for_6.txt`.

4. The original recipe is for how many people? 4 people.

5. What would you change to cook for 10 people? Set `PEOPLE = 10` (and optionally `OUTPUT_FILE = "tolma_for_10.txt"`).

6. What happens if `tolma.txt` is missing? `open(path)` raises a `FileNotFoundError` and the program stops.

