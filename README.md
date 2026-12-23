# Prompt log: Nexlevr beginner tasks

Nexlevr AI-Native Full Stack internship, Beginner, Task 03. While building Task 01 (rebuild a Nexlevr section) and Task 02 (Nexlevr link-in-bio page), I kept a log of the prompts I gave the AI assistant, what it got wrong and how it was fixed.

| # | Task | Prompt | What went wrong | How it was fixed |
|---|------|--------|-----------------|------------------|
| 1 | 01 | "Rebuild one section of nexlevr.app in Next.js and Tailwind." | The obvious section, the hero, is a full-screen video of the founder, so there was nothing to rebuild in code. The new Next.js version also changes some conventions, so old patterns could break. | Picked the "Four practices. One studio." services cards instead, and checked the docs bundled with this Next.js version before writing code. |
| 2 | 01 | "Make it work down to phone width." | The desktop design (one wide card and three slim columns with sideways titles) is unreadable on a phone. | Below 1024px the same four practices turn into a tap-to-open accordion with a + that turns into a ×. |
| 3 | 01 | "Don't upload it first. Show it to me." | The static export pointed every script, style and font at the site root (`/_next/...`), and the preview host refused folders whose names start with an underscore, so the page could not load its files. | Exported with `output: "export"`, renamed `_next` to `assets` and made every path relative. |
| 4 | 01 | "Add a bit more animation, something cool, catchy and classy." | The first attempt only changed one line of text, so nothing looked different. | Added real motion: words rising into the heading, a shimmer on "One studio.", cards staggering in on scroll, the title flipping up letter by letter, and a red light that follows the cursor. |
| 5 | 01 | "The animations are still the same." | The new scroll reveal hid the section until JavaScript ran, so if a script failed to load the section would stay invisible. | The section is only hidden after the component has mounted, and all motion switches off for people who ask their device for reduced motion. |
| 6 | 01 | "Put it on GitHub, but don't make it public yet." | The commits carried a placeholder email, so they would not show on my GitHub profile. | Rewrote the commit author to my GitHub address and created the repo as private. |
| 7 | 02 | "Build the Nexlevr link-in-bio page: dark background, red accent, bold type, all five links." | Copying the Task 01 setup skipped every folder called `components`, including one inside Next.js itself, and the build crashed with "Cannot find module". | Reinstalled the packages cleanly with `npm ci`, then the build passed. |

## What I took from it

- Say what "done" looks like in the prompt (a link that opens on a phone, motion you can actually see), because the first answer often stops short of it.
- Check the result yourself after every change. Two of the seven problems above only showed up when looking at the real page.
- Keep the fixes small and test after each one.
