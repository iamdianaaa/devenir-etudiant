Hasmik Eyramjyan




From Session 5


1\. Git: Wrong directory


What happened: I ran git status, but Git showed that this was not a repository.

My guess: I was in the wrong folder.

How I checked: I used pwd to check my location.

The fix: I used cd bughunt to enter the correct folder.

Did it work? Yes, git status worked again.



2\. Git: Wrong filename


What happened: I ran cat tolmaa.txt, but the file could not be found.

My guess: I typed the filename incorrectly.

How I checked: I used ls and found that the correct name was tolma.txt.

The fix: I ran cat tolma.txt.

Did it work? Yes, the recipe appeared.



3\. Git: Forgot to add a file


What happened: I created lavash.txt but Git could not commit it.

My guess: I forgot to add the file.

How I checked: I ran git status and saw that the file was untracked.

The fix: I ran git add lavash.txt and then committed it.

Did it work? Yes, the file was committed.



4\. Git: Wrong branch name


What happened: I ran git switch desert, but Git could not find the branch.

My guess: I typed the branch name incorrectly.

How I checked: I checked the correct name in the instructions.

The fix: I ran git switch -c dessert.

Did it work? Yes, I switched to the new branch.



5\. Python: NameError


What happened: Python showed that totl was not defined.

My guess: I made a spelling mistake.

How I checked: I checked the variable names and found total.

The fix: I changed totl to total.

Did it work? Yes, the average was calculated correctly.



6\. Python: Wrong data type


What happened: The program printed 500500500 instead of 1500.

My guess: The price was a string, not a number.

How I checked: I checked the price variable.

The fix: I used int(price) \* 3.

Did it work? Yes, the result was 1500.



7\. Python: FileNotFoundError


What happened: Python could not find recipe.txt.

My guess: The filename was incorrect.

How I checked: I checked the folder and found recipes.txt.

The fix: I changed the filename in the code.

Did it work? Yes, the file opened successfully.



8\. Python: IndexError


What happened: Python showed an index error.

My guess: I tried to access an element that did not exist.

How I checked: I checked the list and saw that its indexes were 0, 1 and 2.

The fix: I changed days[3] to days[2].

Did it work? Yes, the program printed Wed.




From my own work


Git: Wrong branch


When and where: While working on my project in Git Bash.

What happened: I made changes to files, but later noticed that I was working on the main branch instead of my own branch.

My guess: I forgot to switch branches before editing the files.

How I checked: I used git branch to see the current branch.

The fix: I created and switched to a new branch using git checkout -b my-branch.

Did it work? Yes, I continued working on the correct branch.





Treasury Map


1\. What does the program do?

It changes recipe amounts for a different number of people.


2\. Which file does it read?

tolma.txt


3\. Which file does it create?

tolma_for_6.txt


4\. How many people is the original recipe for?

4 people.


5\. What would you change for 10 people?

I would change PEOPLE = 6 to PEOPLE = 10.


6\. What happens if tolma.txt is missing?

Python shows a FileNotFoundError and stops the program.
