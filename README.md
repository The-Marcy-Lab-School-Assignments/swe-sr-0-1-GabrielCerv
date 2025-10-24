# Technical Writing Assignment

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

## Prompt 1

A good technical explanation often uses a metaphor to help others understand a complex concept. Choose a metaphor to represent a Git commit. 

In a few brief paragraphs, use your chosen metaphor to explain:
* What a commit is
* How a commit is created (include the command-line syntax)
* Why commits are useful in version control.
* Why it is important to write descriptive clear messages in team settings.

### Response 1

A Git commit is like recording a highlight play in a basketball game.
Imagine your basketball team is playing a long season, and every game is full of passes, shots, and plays. You don’t record every second of practice, but after each game, you save the highlights. The most important moments that show your team’s progress. A Git commit works the same way: it captures a “highlight” of your project at a specific point in time, saving your progress before moving on to the next big change.
To make a commit, you first choose which “plays” to record using git add ., which stages all the work you want to include. Then, you officially record that highlight with git commit -m "message". For example:
 
 // first comes add 

 git add 

// then you use git commit 

 git commit -m "Add a feature that tracks players stats"

Commits are useful in this version code because its like looking back at your old "highlight plays" and reviewing what you have done in the past and bringing it into the light again.

Commit messages are also essential because they are like a coaches "playbook" relaying messages to all of the other parts of the teams like the players or other coaches, so that communication is organized clearly, and the players know what to do on the court just like workers know what to do when reading those commmited messages.