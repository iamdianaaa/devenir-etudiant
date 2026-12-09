# **[Chalikyan Armenuhi]** 

# **From Session 5** 

# **1. [not right file,Error:Not a git repository]** 

- **What happened** : After leaving the bughunt folder,I ran git status and got an error,fatal:not a git repository 

- **My guess** : I left the bughunt folder and ran git status.Git gave an error because Git knows only bughunt folder. 

- **How I checked** : I checked my current folder and saw that I was in User,not in bughunt 

- **The fix:** I went back into user folder then into bughunt folder-cd  bughunt and then ran git status 

- **Did it work?** Yes,when I run inside burghund it worked 

# **2. [doesn’t recognize the file.Extra “a” in the file name]** 

- **What happened** : It didn’t recognize my file,cat;tolma.txt:No such file or directory 

- **My guess:** I wrote the file’s name incorrect 

- **How I checked:** I checked my files in the folder 

- **The fix:** At first,I wrote cat tolmaa.txt but my file’s name tolma.txt so I ran cat tolma.txt 

- **Did it work?** Yes, it recognized my file 

# **3. [Forgot git add before commiting]** 

- **What happened:** It didn’t confirm my changes 

- **My guess** : I didn’t add Lavash file 

- **How I checked** : Ran git status and saw lavash.txt wasn’t existed 

- **The fix** : I add Lavash.txt,git add lavash.txt and then run git commit – m “Add Lavash” 

- **Did it work?** Yes,it worked 

# **4. [doesn’t recognize the branch]** 

- **What happened** : I want to go desert branch, but it didn’t find 

- **My guess:** There was no desert branch 

- **How I checked:I** I checked if I had desert branch 

- **The fix** : at firs I checked if I had Desert branch when I saw I didn’t have I wrote git switch -c desert to add the branch then I wrote git switch desert to go branch desert 

- **Did it work?** Yes,it found the branch 

# **5. [Not right variable]** 

- **What happened:** The code didn’t work 

- **My guess:** I wrote the variable incorrectly 

- **How I checked** :I read the error message and changed the variable 

- **The fix:** I wrote totl but right variable is total so I fixed it 

- **Did it work?** Yes, when I fixed it worked 

# **6. [Multiplying text instead of number]** 

- **What happened:** I wanted that my code counted 500*3 but it showed me 500500500 

- **My guess** :I wrote the sign incorrectly 

- **How I checked:** I checked the sign around 500 

- **The fix:** At first ,I wrote “500” as text but I fixed and then I wrote only 500 as number 

- **Did it work?** Yes,It counted and showed me the answer 1500 

# **7. [incorrect file]** 

- **What happened** : It couldn’d find my file “recipe.txt” 

- **My guess:** I don’t have that file or it wasn’t in the correct document 

- **How I checked:** there were 2 examples how to check.The first one I can add recipe.txt file or I must check if my file is is in another document. 

- **The fix:** I checked I didn’t have recipe.txt file so I added it and then printed it 

- **Did it work?** Yes, it printed the recipe 

# **8. [Incorrect quantity of indexes]** 

- **What happened:** The code didn’t know what to print 

- **My guess:** I took the incorrect index 

- **How I checked:** I counted my indexes 

- **The fix** : there was 3<sup>rd</sup> index but there was no 3<sup>rd</sup> index,so I change it to the 2<sup>nd</sup> index.I could also change 0 or 2 indexes. 

- **Did it work?** Yes,it printed 2<sup>nd</sup> index 

# **From my own work** 

**[I went into wrong file again]** 

   - **When and where:** going back into another file in the classroom 

   - **What happened:** It still couldn’t find the file I wanted 

   - **My guess:** I wrote a command, but I wrote a wrong file and it went into wrong folder 

   - **How I checked** : I checked which folder I was in 

   - **The fix:** at first I wrote cd.. and it went one step back but I must wrote cd user bughunt to go into that folder not one step back 

   - **Did it work?** Yes,It found the folder 

- 1 What does the program do ? It changes the recipe quantities for more or fewer people 

- 2 Which file does it read? It reads tolma.txt 

- 3 Which file does it create? It creates tolma_for_6.txt. 

- 4 The original recipe is for how many people? The original recipe is for 4 people 

- 5 What would you change to cook for 10 people? I would change people=6 to people=10.The program would multiply each ingredient amount by 10/4 

- 6 What happens if tolma.txt is missing? The program will show Filenot found because it cannot find or open tolma.txt 

