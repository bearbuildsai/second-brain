<img src="pictures/banner.png" alt="Second Brain: a folder of notes about you that Claude reads by itself" width="100%">

# Second Brain

Tired of telling Claude the same thing in every new chat? Say it once. Claude writes it down, and the next chat reads it.

The notes are normal text files in a normal folder on your own computer. You don't need to know how to code.

**[Set it up](#set-it-up)** · **[The setup text](#the-setup-text)** · **[Test it](#test-it)** · **[Add your old notes](#add-your-old-notes)** · **[Use another AI](#use-another-ai)** · **[Free plan](#on-the-free-plan)**

<img src="pictures/how-it-works.png" alt="You tell Claude you hate cilantro, Claude makes a note, and next week a new chat leaves cilantro out of your tacos" width="100%">

## Set it up

You need a computer, the [Claude desktop app](https://claude.com/download) and a paid Claude plan.

### 1. Make an empty folder

Call it `Brain`. Your desktop is a fine place for it.

<img src="pictures/step-1.png" alt="Right-click on the desktop, New, Folder, and an empty folder called Brain" width="100%">

### 2. Pick that folder in Claude

Open the Claude app and go to **Code**. Press the folder button near the message box, choose **Open folder** and pick `Brain`. Leave **Local** on.

Claude may ask if you trust this folder. You just made it, so you can say yes.

<img src="pictures/step-2.png" alt="The Code part of the Claude app with the folder button and Open folder" width="100%">

> The pictures are drawings. The app changes sometimes, so a button may be in a slightly different place for you.

### 3. Paste the setup text

Copy the [setup text](#the-setup-text), paste it into Claude and send it. If Claude asks for permission to write files, take a look first. If it looks right, allow it.

<img src="pictures/step-3.png" alt="Copy the setup text, paste it into Claude and send it" width="100%">

### The setup text

The copy button is in the top right corner of the box.

```text
This folder is going to be my second brain: a place for notes about me that you read and you write. Please set it up. Don't ask me any questions. If something is missing, leave it empty. You'll fill it in while we work together.

Look at the folder first. If there are files in it already, don't delete or change any of them. Only add what's missing. If there is already a CLAUDE.md or AGENTS.md, add the lines from step 6 or 7 to the end of it.

1. Make four folders: notes, projects, daily, archive. Put an empty file called ".gitkeep" in every folder that has nothing else in it.

2. Make "About-Me.md" with four headings: "Who I am", "What I do", "How I want answers", "What I like and don't like". Leave the space under them empty. Don't guess.

3. Make "NOTES.md". This is the list of all my notes. One line per note: a link to the file, and what's in it. Write that explanation at the top of the file.

4. Make "daily/done-log.md". One line per finished job: the date, the job, what got done, what's left. The newest line goes on top. Write that explanation at the top of the file, then add this setup as the first line.

5. Make "RULES.md" and write these rules in it:

Reading
- At the start of every chat, read About-Me.md, NOTES.md and the 10 newest lines of daily/done-log.md.
- Before you start a job or answer a question, check the list in NOTES.md. If a note fits, open it and follow it. Never say "I don't know" before you've looked in the notes.

Writing
- When I say "write that down", always make a note in the notes folder. If there is already a note about it, update that one.
- When I correct you, write it down without being asked: what I want, why I want it, and the date. If I didn't say why, don't make up a reason.
- When you learn something about me that will stay true, add one line to About-Me.md, even if I didn't ask. If there's more to say, make a note too.
- Before you save something I didn't ask you to save, ask yourself: will this still help in six months? If not, leave it out.
- Every note has the date and my own words in quotes. Never write your own idea as if I said it. If you're not sure, write "not sure" in the note.
- One file, one thing. Decisions about a project go in the projects folder, one file per project. Every new file in notes or projects gets its line in NOTES.md.
- After you save something, tell me in one sentence what you wrote and in which file.

Changing
- When I change my mind, move the old note to the archive folder and write a new one. Then fix the lines about it in NOTES.md and About-Me.md. If the old thing was only a line in About-Me.md, move that line to archive/old-lines.md with the date. Never delete a note.
- If two notes say the same thing, put them together in one note and move the other one to the archive.

Finishing
- When a job is done, add one line at the top of the list in daily/done-log.md: the date, the job, what got done, what's left. Saving a note is not a job.

Never
- Never write passwords, card numbers, ID numbers or secret keys in any file, even if I ask you to. Tell me why you didn't, and don't repeat the secret in your answer.

6. Make "CLAUDE.md" with these three lines, so you read these files by yourself in every chat:
@RULES.md
@About-Me.md
@NOTES.md

7. Make "AGENTS.md" for other AIs. One sentence: before you do anything, read RULES.md, About-Me.md and NOTES.md, and follow the rules in RULES.md.

When you're finished, check that every file is there. Then tell me in a few short lines what you made, and ask me to test it by typing this: "I hate cilantro. Write that down."
```

### 4. That's it

Claude makes these files and folders for you. `About-Me.md` starts out empty. Claude fills it in while you two work.

<img src="pictures/your-folder.png" alt="About-Me, RULES and NOTES files, and the notes, projects, daily and archive folders" width="100%">

## Test it

1. Tell Claude: `I hate cilantro. Write that down.` Look in the `notes` folder. There should be a new note.
2. Open a **new chat** with the `Brain` folder picked again, and ask: `What should you leave out of my tacos?`
3. If it says cilantro, your second brain works.

<img src="pictures/test.png" alt="The first chat saves the cilantro note, the new chat answers: Cilantro" width="100%">

If it doesn't know, check that the `Brain` folder is picked in the new chat. A normal chat can't see these notes, and neither can your phone.

## Add your old notes

Drop them in the folder and say:

```text
Read these, and save what I'll need again.
```

## Use another AI

If the other AI can open a folder on your computer, pick `Brain` there and paste this:

```text
This folder is my second brain: notes about me. Before you do anything, read RULES.md, About-Me.md and NOTES.md. Follow the rules in RULES.md, and when you learn something about me, write it here the same way. If you can't write in this folder, tell me. When you're done reading, tell me who I am in three sentences.
```

<img src="pictures/other-ai.png" alt="Claude, ChatGPT and the next AI all use the same Brain folder" width="100%">

## On the free plan

You don't get the folder part, but you can do this:

1. At the end of a long chat, say: `Make a short list of everything I corrected you on.`
2. Make a project in Claude and add that list to it.

Every chat in that project knows your list. New corrections you add yourself.

## Be careful

- Don't put passwords, card numbers or ID numbers in your notes. The files are on your computer, but when an AI reads a note, that text goes to the company that makes the AI.
- Make a copy of the folder once in a while. If you put it on GitHub, make the repo **private**.

Stuck somewhere? Ask under the video on [Bear Builds](https://www.youtube.com/@BearBuildsAI).
