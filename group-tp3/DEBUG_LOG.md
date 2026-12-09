
## Iveta Ohanyan

### From Session 5

#### 1. Git says "not a git repository"

-   **What happened:** I tried to run git status but got an error saying it's not a git repository.
-   **My guess:** I was in the wrong folder, or I forgot to initialize git.
-   **How I checked:** I looked at the folder path in the terminal.
-   **The fix:** I ran git init to create a new repository.
-   **Did it work?** Yes, the error went away.

#### 2. Permission denied (publickey)

-   **What happened:** I couldn't push my code because of a publickey error.
-   **My guess:** My computer didn't have the right SSH key set up for GitHub.
-   **How I checked:** I tried ssh -T git@github.com and it failed.
-   **The fix:** I generated a new SSH key and added it to my GitHub account.
-   **Did it work?** Yes, I can push now.

#### 3. Git merge conflict

-   **What happened:** I tried to pull changes, but git said there was a merge conflict.
-   **My guess:** Someone else changed the same line of code that I changed.
-   **How I checked:** I opened the file and saw the <<<<<<< and >>>>>>> markers.
-   **The fix:** I manually edited the file to keep the correct code and removed the markers. Then I did git add and git commit.
-   **Did it work?** Yes, the conflict was resolved.

#### 4. Uncommitted changes error

-   **What happened:** I tried to switch branches, but git wouldn't let me.
-   **My guess:** I had unsaved changes in my working directory.
-   **How I checked:** I ran git status and saw red files.
-   **The fix:** I committed my changes or used git stash to save them temporarily.
-   **Did it work?** Yes, I could switch branches.

#### 5. SyntaxError: invalid syntax

-   **What happened:** My Python code wouldn't run and gave a SyntaxError.
-   **My guess:** I forgot a colon : at the end of a statement or a loop.
-   **How I checked:** I looked at the error message.
-   **The fix:** I added the missing colon.
-   **Did it work?** Yes, the code ran.

#### 6. IndentationError

-   **What happened:** Python complained about unexpected indent.
-   **My guess:** I used spaces in one line and a tab in another.
-   **How I checked:** I turned on "Render Whitespace" in VS Code to see the spaces.
-   **The fix:** I fixed the indentation to be consistent (all spaces).
-   **Did it work?** Yes.

#### 7. NameError: name is not defined

-   **What happened:** I tried to print a variable, but Python didn't know what it was.
-   **My guess:** I made a typo in the variable name or forgot to define it.
-   **How I checked:** I searched for the variable name in my code.
-   **The fix:** I fixed the typo in the variable name.
-   **Did it work?** Yes.

#### 8. ModuleNotFoundError (import pandas)

-   **What happened:** I tried to import a library like pandas, but it failed.
-   **My guess:** The library wasn't installed in my current Python environment.
-   **How I checked:** I looked at the packages installed.
-   **The fix:** I ran pip install pandas in the terminal.
-   **Did it work?** Yes.

### From my own work

#### Pull Request wouldn't merge

-   **When and where:** Creating a PR on GitHub from my branch.
-   **What happened:** I created a PR, but GitHub said "This branch has conflicts that must be resolved".
-   **My guess:** The main branch was updated while I was working on my branch.
-   **How I checked:** I looked at the PR page on GitHub.
-   **The fix:** I pulled the latest main branch to my computer, merged it into my branch, fixed the conflicts locally, and pushed.
-   **Did it work?** Yes, the PR was merged.



### Answers to the questions (Slides 18-19)

1.  **What does the program do?**
    It reads a recipe from a file, scales the ingredient amounts for a different number of people (from 4 to 6), and saves the new scaled recipe to a new output file.
2.  **Which file does it read?**
    It reads the `tolma.txt` file.
3.  **Which file does it create?**
    It creates the `tolma_for_6.txt` file.
4.  **The original recipe is for how many people?**
    The original recipe is for 4 people (as indicated by the comment in the code and the calculation `PEOPLE / 4`).
5.  **What would you change to cook for 10 people?**
    I would change the `PEOPLE = 6` variable to `PEOPLE = 10`. The calculation `PEOPLE / 4` will then automatically scale the recipe for 10 people.
6.  **What happens if tolma.txt is missing?**
    The program will crash and throw a `FileNotFoundError` when it tries to open the file to read the recipe.