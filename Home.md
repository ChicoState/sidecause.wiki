# SideCause

SideCause is a hub where people can post community service tasks, offering money or other rewards, and where people looking for work can find them. This phase focused on letting job seekers browse available tasks and filter them by distance, job type, and pay.

## UX Team Members

* **Elijah Coleman https://github.com/EscGit/ux-Elijah#elijahs-ux-journal** - Created User story 5, Created User story 31, Phase 1 executive summary, Wiki Home page, Personas and Scenarios, Team Agreement and Planning, Competitive Analysis, Heuristic Evaluation, Design convergence, Getting started with wireframes, Second Sprint Planning, Sketches and Diagrams, Planned sprint 2 with software engineering team, Created Login, Create Account, job wireframes, Phase 2 executive summary, wireframe page, Helped create prototype, helped moderate two usability tests, wrote Third summary
* **Jasper Eerkens https://github.com/j4sperneedshelp/ux-jasper** - Phase 1 Report, Personas and Scenarios, Team Agreement and Planning, Competitive Analysis, Heuristic Evaluation, Design convergence, Divergent sketch, Created user profile page, posts page, and help page wireframes, Planned sprint 3 with software engineering team, Wrote summary report for phase II, wireframe page, Wrote full 3rd sprint report, helped moderate four usability tests, Helped create prototype 


#User-Centered Design Artifacts

* [Personas and Scenarios](Personas-and-Scenarios/)
* [Sketches and Diagrams](sketches/)
* [Wireframes](Sidecause-Wireframes) 
* [Prototype](https://www.figma.com/proto/WQpX5MpacujZnoRjoEJJYB/Prototype?node-id=2008-1136&starting-point-node-id=2008%3A1136&t=9Yi7ytGScWODr6iL-1)

# Phase I: Analyzing Users, Competitors, and Initial Designs

**Executive Summary**


Sprint one combined early UX research with the first build of SideCause, a web-based community post board.

- **Research findings:**
  - Craigslist and Facebook Marketplace lack job-type filtering, and Craigslist's interface feels dated
  - JustServe filters by type but only targets unpaid volunteer work
  - Personas showed some users want passion projects, and students need distance filters
  - Sketches placed the Filter menu directly on the main page to reduce friction
- **App progress:**
  - Landing, Login, Create Account, and Posts pages built as visuals only
  - Buttons and interactions not yet functional; Post page pending merge
  - Filters and search not yet designed or built
- **Sprint planning:**
  - Browse-by-filter goal deferred in favor of login and post creation
  - Completed work will be documented as retroactive user stories
- **Caveats:** Only two UX team members, so findings come from a small sample

[Full phase I report](Phase-I-Analyzing-Users-Competitors-and-Initial-Designs/)

# Phase II: Refining interaction and designing wireframes

**Executive Summary**

Sprint two combined wireframe design with cognitive walkthroughs to test how users interact with SideCause.

- **Research findings:**
   - Two external users completed walkthroughs for the personas Adam (finding a nearby weekend job) and Ralph (posting a neighborhood cleanup job)
   - Users found no option to sign up for a job and no "submit post" button
   - Job listings didn't show pay or distance, so users had to open each listing
   - Nothing confirmed that a post was created beyond seeing it on the listings page
- **Design progress:**
   - Wireframes created to show how interaction with the app will look and feel
   - Overall layout was serviceable, but missing features needed for core functionality
- **Planned changes:**
   - Add job sign-up and submit post buttons
   - Show pay and distance on the listings page and add post confirmation feedback
   - Fixes are surface-level and don't require major technical changes
- **Caveats:** 
   - Only two external users and the Susie scenario wasn't tested. 
   - The team isn't professionally trained, so wireframes may have made walkthroughs easier and hidden other issues

[Full phase II report](Phase-II-Refining-interaction-and-designing-wireframes/)

# Phase III: Usability Testing with a Functional Prototype

## Executive Summary

Sprint three focused on building a functional prototype from our wireframes and testing it with a six-task protocol. Six participants completed the tasks and rated ease of use and satisfaction on a 1-5 scale.

* **Research findings:**
  * Ease of use ranged from 4.17 to 5.0 and satisfaction from 4.33 to 4.83 across tasks
  * All six users completed Tasks 1, 3, 5, and 6; five of six completed Tasks 2 and 4
  * The location filter, kept separate from the other filters, tested best (ease of use M = 5.0)
  * Only one of six users used the filter menu as intended to find an "easy" job; most scrolled and judged difficulty from descriptions
  * Difficulty ratings weren't shown on the main listings page
  * Three of six users wanted confirmation that a job was posted successfully
  * The "sign up" button on job pages made some users think they had to register for the site
  * Several users looked for their past posts on the posts page rather than the account page
* **Study design:**
  * Six tasks: create a listing, find an easy high-paying job, find a nearby job, create an account, find a previous post, and edit username/avatar
  * The protocol was more summative than formative, since the engineering team's design was nearly final
* **Planned changes:**
  * Rename "location" in the filter menu to "distance"
  * Add a "forgot password" button to the login screen
  * Add search for a user's previously posted and completed jobs
  * Swap the "submit" and "back" button placement on the profile settings page and enlarge the settings button
* **What worked:**
  * The job posting workflow, the separate location filter, and the general authentication setup
* **Caveats:**
  * Small sample (n = 6), so more issues would likely surface with more testers
  * Neither usability team member is a professional, and the prototype and protocol could be improved
  * Some feedback reflected prototype limits (no logged-in/logged-out states) rather than the design itself

[Full phase III report](Phase-III-Prototypes-and-User-Testing/)