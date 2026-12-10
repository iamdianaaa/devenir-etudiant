

## Lilit Bektashyan

### From Session 5

#### 1. Git status says "not a git repository"
 
-   **What happened:** I ran `git status`, but Git showed "not a git repository".
-   **My guess:** I was in the wrong folder.
-   **How I checked:** I ran `pwd` and checked my current location.
-   **The fix:** I used `cd bughunt` to return to the repository.
-   **Did it work?** Yes. `git status` worked again.

#### 2. File not found: `tolmaa.txt`

-   **What happened:** I tried to open `tolmaa.txt`, but the terminal showed that the file did not exist.
-   **My guess:** I typed the filename incorrectly.
-   **How I checked:** I used ls to check the files in the folder.
-   **The fix:** I used `cat tolma.txt` instead.
-   **Did it work?** Yes. I could see the tolma recipe.

#### 3. Changes were not committed

-   **What happened:** I tried to commit `lavash.txt`, but Git did not include the file.
-   **My guess:** I forgot to add the file to the staging area.
-   **How I checked:** I ran git status and saw that lavash.txt was not staged.
-   **The fix:** I ran `git add lavash.txt` and then `git commit -m "Add lavash"`.
-   **Did it work?** Yes. The file was committed successfully.

#### 4. Wrong branch name

-   **What happened:** I tried to switch to a branch called desert, but the correct name was dessert.
-   **My guess:** I made a spelling mistake in the branch name.
-   **How I checked:** I checked the branch name in the instructions.
-   **The fix:** I used `git switch -c dessert` to create and switch to the correct branch.
-   **Did it work?** Yes. I switched to the dessert branch.

#### 5. NameError: variable not defined

-   **What happened:** Python showed a NameError on line 3 because `totl` was not defined.
-   **My guess:** I made a spelling mistake in the variable name.
-   **How I checked:** I checked line 3 and saw that the correct variable was total.
-   **The fix:** I replaced `totl` with `total`.
-   **Did it work?** Yes. Python calculated the average correctly.



#### 6. Wrong result because of a string

-   **What happened:** The program printed 500500500 instead of 1500.
-   **My guess:** The price was stored as a string, not a number.
-   **How I checked:** I checked the variable `price` and saw that it was written as `"500"`.
-   **The fix:** I changed it to `price = int("500")`.
-   **Did it work?** Yes. The program printed 1500.

#### 7. FileNotFoundError

-   **What happened:** Python could not find recipe.txt.
-   **My guess:** The filename was incorrect.
-   **How I checked:** I checked the folder and found a file called `recipes.txt`.
-   **The fix:** I changed `recipe.txt` to `recipes.txt`.
-   **Did it work?** Yes. Python could open the correct file.

#### 8. IndexError: list index out of range

-   **What happened:** Python showed an IndexError on line 2.
-   **My guess:** I used an index that did not exist in the list.
-   **How I checked:** I checked the list and saw that it had only three elements.
-   **The fix:** I changed `days[3] to days[2]`.
-   **Did it work?** Yes. Python printed Wed.


### From my own work

#### 9. SSH authentication failed

-   **When and where:** While connecting my MacBook to GitHub.
-   **What happened:** GitHub showed "Permission denied (publickey)".
-   **My guess:** My existing SSH key was not accepted by GitHub.
-   **How I checked:** I tested the SSH connection using `ssh -T git@github.com`.
-   **The fix:** I created a new SSH key, added it to my GitHub account and tested the connection again.
-   **Did it work?** Yes. GitHub successfully authenticated my account. 
  
             Treasure Map answers

I created my own repository and worked with Git commands.

I checked the repository status using git status.

I learned that I must be inside the repository folder before using Git commands.

I corrected the filename tolmaa.txt to tolma.txt.

I added lavash.txt to the staging area using git add lavash.txt before committing.

I created the correct branch dessert using git switch -c dessert.