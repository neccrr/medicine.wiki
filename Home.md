# Documentation

These pages, and the student help, are also published to the [GitHub
wiki](https://github.com/neccrr/medicine/wiki) on every push to `major`
(`.github/workflows/wiki.yml`). Edit them here: the wiki is a generated copy.

**Students:** the help for using the app is built in. Open **Help** in the
app's sidebar, or go to [/docs](https://medicine.necr.help/docs). Its pages
are written in [`content/help/`](https://github.com/neccrr/medicine/tree/major/content/help).

## Adding and editing study material

- [Content guide](Content-guide): where every kind of material goes, the
  file formats with examples, figures and images, the privacy checklist, and
  the checks to run.

## Working on the code

- [Architecture](Architecture): how the app is put together, the pages,
  the build and prerender, offline support, and what each `src/lib` module
  does.
- [Development](Development): running it locally, scripts, tests,
  conventions, and recipes for common changes.
- [Storage and sync](Storage-and-sync): the `localStorage` key registry,
  merge rules, the sync round and the database.
- [Database](Database): the MongoDB connection, every collection's
  documents and indexes, what each request reads and writes, sizes, privacy,
  testing and operations.
- [MongoDB Atlas cluster](MongoDB-Atlas-cluster): the cluster's tier, region, replica set
  and network access, its limits, and how to scale it.
- [3D anatomy atlas](3D-anatomy-atlas): the `/atlas` page's models, where they
  come from and their licence, the viewer, and how to rebuild them from
  Z-Anatomy.
- [API reference](API-reference): every `/api` route with its requests and
  responses.
- [How the numbers are worked out](How-the-numbers-are-worked-out): every formula and
  constant, from the Virtual Lab's muscle model to readiness, today's plan,
  streaks and leaderboard points.

## Running it

- [Deploying](Deploying): Vercel, environment variables, MongoDB Atlas,
  Google sign-in, the AI provider, the Class Drive and search engines.

## Student help

The same pages as **Help** in the app ([/docs](https://medicine.necr.help/docs)).

### Start here

- [Getting started](Help-Getting-started): What the app is, how it's organised by block and subject, studying as a guest, and installing it to work offline.
- [Search and shortcuts](Help-Search-and-shortcuts): Finding any card, question or chapter, the command palette, and every keyboard shortcut in one table.

### Study

- [Flashcards](Help-Flashcards): How a review session works, what each grade button does to a card's next review, tag filters and your hardest cards.
- [Image occlusion](Help-Image-occlusion): Learning anatomy figures label by label: review and browse modes, the gallery, zoom and every key that helps.
- [Quizzes](Help-Quizzes): Taking a quiz, sections of big banks, reviewing missed questions, and why the order changes every time.
- [Timed exams](Help-Timed-exams): Practice block exams from past papers: real exam or instant feedback mode, flags, the timer and reviewing afterwards.
- [Virtual Lab](Help-Virtual-Lab): The PhysioEx skeletal muscle simulator: stimulating, measuring, recording data, plotting and checking your answers.

### Read

- [Ebooks and summaries](Help-Ebooks-and-summaries): Reading chapters and summaries, marking chapters done, text size and the accessible font, and printing.
- [Modules and the Class Drive](Help-Modules-and-the-Class-Drive): Lecture and practicum PDFs, and the class's live Google Drive: slides, recordings, tutorials and exam files.
- [3D anatomy](Help-3D-anatomy): The 3D body: turning it, switching body systems, naming any structure, landmarks and where each muscle attaches.
- [Knowledge map](Help-Knowledge-map): One map of every concept in the course: what links to what, where to read about it, and how well you know it.

### Plan and track

- [Exam plan and today's plan](Help-Exam-plan-and-todays-plan): Setting your exam date, the readiness score, the phases before an exam, and how today's checklist is chosen.
- [Progress, streaks and backups](Help-Progress-streaks-and-backups): What the Progress page shows, how streaks and the heatmap count, weak spots, milestones and backing up as a guest.
- [Alfond and Explain this](Help-Alfond-and-Explain-this): The study assistant and the Explain this panel: what they can see, the daily AI allowance and turning them off.

### Your account

- [Accounts and sync](Help-Accounts-and-sync): Creating an account, signing in with Google, how progress syncs between devices, and signing out safely.
- [Leaderboard](Help-Leaderboard): Joining or leaving the leaderboard, your display name, and how points for the week, all time and streaks are earned.
- [Your data and privacy](Help-Your-data-and-privacy): What is stored on your device and in your account, who can see what, and how to download or delete it all.

### Help

- [Troubleshooting and FAQ](Help-Troubleshooting-and-FAQ): Fixes for the common problems: missing progress, sign-in trouble, the app not updating, PDFs not loading and more.
