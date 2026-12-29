# Hi, I'm Belinda

I study IT and computer science at McGill. I like building AI and accessibility tools that people can use without having to learn them first.

## Open source: NVDA

[NVDA](https://github.com/nvaccess/nvda) is a free screen reader that lets blind and low-vision people use Windows by listening to it. It has [more than 250,000 users](https://www.nvaccess.org/) and is available in over 50 languages. I fix bugs in it, in Python.

- **In review: [add-on updates that match your settings](https://github.com/nvaccess/nvda/pull/21355).** NVDA's update window listed beta versions people hadn't chosen, then skipped them when they pressed "Update all". My fix makes the list match what actually gets installed, with 11 unit tests.
- **Merged: [a symbol NVDA skipped](https://github.com/nvaccess/nvda/pull/21319).** NVDA said nothing when it reached ☭ in a text. Now it reads it aloud, so listeners don't miss it.

## Things I've worked on

- **[MinimEyes](https://github.com/BelGuan/MinimEyes)**: an AI that speaks first, for patients who can only move their eyes. It works with an ordinary webcam. Built with a team at McGill CodeJam 16. [Watch the demo](https://www.youtube.com/watch?v=xO-heRdDVAc)
- **[Events Associate](https://github.com/BelGuan/events-associate-takehome)**: a Claude Code plugin that handles event-planning requests in plain English, and asks before it sends anything.
- **[Commission Board](https://github.com/BelGuan/commission-board)**: a marketplace for commissioning custom art, with a React frontend and a FastAPI backend.
- **[Chore Chart](https://github.com/BelGuan/chore-chart)**: a chore schedule for a shared home, with photo proof, points and rewards.

Mostly Python, JavaScript, React and FastAPI.
