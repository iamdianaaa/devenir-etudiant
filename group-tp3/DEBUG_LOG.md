## Hrant Safaryan

### From Session 5

#### 1. git status says "not a git repository"

-   **What happened:** I ran `cd ..` and then `git status`. I expected to see the status of my repository, but I got `fatal: not a git repository (or any of the parent directories): .git`.
-   **My guess:** I left the bughunt folder, so I am in the wrong folder.
-   **How I checked:** I ran `pwd`. It showed my home folder, not the `bughunt` folder.
-   **The fix:** `cd bughunt`
-   **Did it work?** Yes. `git status` works again.

#### 2. cat cannot find tolmaa.txt

-   **What happened:** I wanted to show the tolma recipe with `cat tolmaa.txt`, but I got `cat: tolmaa.txt: No such file or directory`.
-   **My guess:** I made a typo in the file name.
-   **How I checked:** I ran `ls` and saw that the file is called `tolma.txt`, with one "a".
-   **The fix:** `cat tolma.txt`
-   **Did it work?** Yes. It printed the recipe.

#### 3. git commit does not save lavash.txt

-   **What happened:** I created `lavash.txt` and ran `git commit -m "Add lavash"`. Git did not make a commit and said there was nothing added to commit, but untracked files were present.
-   **My guess:** I forgot `git add`, so the file was not staged.
-   **How I checked:** I ran `git status`. It listed `lavash.txt` under "Untracked files".
-   **The fix:** `git add lavash.txt` and then `git commit -m "Add lavash"`
-   **Did it work?** Yes. `git log --oneline` shows the "Add lavash" commit.

#### 4. git switch desert fails

-   **What happened:** I wanted to go to a branch called dessert, but I typed `git switch desert`. I got `fatal: invalid reference: desert`.
-   **My guess:** I misspelled "dessert", or the branch does not exist yet.
-   **How I checked:** I ran `git branch` and saw that the branch `desert` does not exist.
-   **The fix:** `git switch -c dessert` (or `git switch dessert` if the branch already exists)
-   **Did it work?** Yes. The terminal shows `(dessert)` as my current branch.


#### 5. NameError: totl is not defined

-   **What happened:** I ran `python a.py` and expected it to print the average. Instead I got `NameError: name 'totl' is not defined. Did you mean: 'total'?` on line 3.
-   **My guess:** I made a typo in a variable name. The variable is called `total`, but the code uses `totl`.
-   **How I checked:** I read the last line of the error first, then looked at line 3. I saw `totl` there, and `total` on line 2.
-   **The fix:** I changed `totl` to `total` on line 3.
-   **Did it work?** Yes. The program prints `Average: 15.0`.

#### 6. Total is 500500500 instead of 1500

-   **What happened:** I ran `python b.py` and expected `Total: 1500`. Python gave no error, but it printed `Total: 500500500`.
-   **My guess:** `price = "500"` is text (a string), not a number, so `price * 3` repeats the text three times.
-   **How I checked:** The quotes around 500 show it is a string. Multiplying a string by 3 repeats it.
-   **The fix:** I changed the code to `total = int(price) * 3`.
-   **Did it work?** Yes. The program prints `Total: 1500`.

#### 7. FileNotFoundError: recipe.txt

-   **What happened:** I ran `python read.py` and expected to see the recipe. Instead I got `FileNotFoundError: [Errno 2] No such file or directory: 'recipe.txt'`.
-   **My guess:** The file name in the code is wrong. The folder has `recipes.txt`, not `recipe.txt`.
-   **How I checked:** I ran `ls` and saw `recipes.txt` and `read.py`, but no `recipe.txt`.
-   **The fix:** I changed `open("recipe.txt")` to `open("recipes.txt")`.
-   **Did it work?** Yes. The program prints the content of the file.

#### 8. IndexError: list index out of range

-   **What happened:** I ran `python d.py` and expected to see the third day. Instead I got `IndexError: list index out of range` on line 2.
-   **My guess:** The list has 3 items, and Python counts from 0, so `days[3]` does not exist.
-   **How I checked:** The valid positions are 0, 1 and 2 (`Mon`, `Tue`, `Wed`). Position 3 is outside the list.
-   **The fix:** I changed `days[3]` to `days[2]`.
-   **Did it work?** Yes. The program prints `Wed`.


### From my own work

#### Terminal stuck on `>` after pasting a multi-line command

-   **When and where:** At home in Git Bash, while creating `a.py` for the Python station.
-   **What happened:** I pasted a `cat > a.py << 'EOF'` block with several lines. Instead of running `python a.py`, the terminal kept showing `>` and waiting for more input.
-   **My guess:** The `EOF` line was not recognized as the end of the block, so `python a.py` became part of the file content.
-   **How I checked:** The screenshot showed that `python a.py` was typed on a `>` line and the prompt never came back to `$`.
-   **The fix:** I pressed Ctrl+C. Then I created the file line by line with `echo '...' > a.py` and `echo '...' >> a.py`.
-   **Did it work?** Yes. After that `python a.py` ran and showed the `NameError`.



### Treasure Map answers

1. The program changes a recipe for more or fewer people.
2. It reads `tolma.txt`.
3. It creates `tolma_for_6.txt`.
4. The original recipe is for 4 people (the code divides `PEOPLE` by 4).
5. I would change `PEOPLE = 6` to `PEOPLE = 10`, and `OUTPUT_FILE` to `tolma_for_10.txt` so the name matches.
6. The program stops with a `FileNotFoundError`. Nothing is saved and "Saved to" is not printed.
