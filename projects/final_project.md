---
layout: assignment
title: "Final Project"
parent: "📝 Projects"
released: true
nav_order: 7
---
 
<!-- prettier-ignore-start -->

# Final Project
{:.no_toc}

## Table of contents
{:.no_toc}

1. TOC
{:toc}

<!-- prettier-ignore-end -->

---

## Overview

The final project will provide hands-on experience designing, implementing, and deploying interactive visualizations. Your project should address a concrete visualization challenge and should propose a novel, creative solution. The final deliverable will take the form of an explorable explanation, deployed as an interactive web page. Project teams should consist of 3-4 people. You may choose to continue with the same teams as Project 3 as well.

In addition to your webpage, you will be responsible for presenting your final results. At the end of the quarter we will have a video showcase for you to share your work.

Prior to diving in, it is helpful to gain a sense of what goes into formulating a successful visualization project and to beware of common pitfalls. We encourage you to read [A Nested Model for Visualization Design and Validation by Tamara Munzner][link].

[link]: http://www.cs.ubc.ca/labs/imager/tr/2009/NestedModel/NestedModel.pdf

## Explorable Explanations

Your task is to create an Explorable Explanation: an interactive article that explains a complex subject to the reader. The dataset needs to be picked from the same list as Project 3. Focus on creating one or more interactive diagrams interlinked with explanatory text or annotations. We urge you to focus on a highly visual and/or interactive experience, as opposed to expecting a viewer to read large amounts of article text.

Some useful references are:

- [Harry Stevens' simulitis visualizations][link2]
- [Visualizations of the Boston subway system][link3]
- [Explorables Site][link4]
- [Idyll Gallery][link5]
- [Bret Victor][link6]
- [Explorable Explanations][link7]

[link2]: https://www.washingtonpost.com/graphics/2020/world/corona-simulator/
[link3]: https://mbtaviz.github.io/
[link4]: https://explorabl.es/
[link5]: https://idyll-lang.org/gallery
[link6]: http://worrydream.com/
[link7]: http://worrydream.com/ExplorableExplanations/

### What if I don’t want to visualize climate or satellite data?

To give more flexibility for final projects, in this quarter's offering of DSC
106, we will allow teams to propose projects that visualize datasets that are
**not** from Project 3 (including datasets outside the climate or environmental domain).
Interested teams must submit their Final Project Proposal by the due date (no
slip days allowed) and specify the following details in addition to the Proposal
requirements:

1. The dataset that you wish to visualize. This dataset must be publicly
   available and have at least 100 rows and 5 columns of data. The data
   **cannot** be synthetic or simulated.

2. A 3-4 sentence paragraph about why this dataset will make for an interesting
   final project.

If your team submits a proposal that doesn't use a dataset from Project 3, the
instructor will either approve or deny your proposal. If your dataset is
approved, you may proceed with your final project using your chosen dataset. If
your dataset is denied, you must use a dataset from Project 3 -- no second
chances! Note that the dataset decision won't affect your proposal grade: you
can receive full credit for the proposal even if your proposed dataset is denied
as long as you fulfill the requirements.

## Project Milestones

The final project consists of the following milestones:

- **Team Formation Form (Mon 11/09, 5:00 pm, No Slip Days)**. Submit the Team Formation Gradescope assignment to register your team for the final project. **Every team must submit this form — even if you are continuing with the same team from Project 3.**
  Anyone who is not part of a team or has not submitted the form by Friday, November 6 at 5:00 PM will be randomly assigned to a team. This is a strict deadline and no adjustments will be made after teams are assigned.

- **Proposal (Thu 11/12, 11:59pm, can use slip days)**. Propose your chosen topic, dataset(s), and team members. We need the following information in the project proposal:
  - Project Title
  - Dataset
  - Brief writeup of what you intend to do (5-10 lines)
  - 5-6 static visualizations on your dataset

Apart from the team registration form, please also submit the Gradescope assignment for the proposal.

- **Initial Prototype (Wed 11/18, 11:59pm, can use slip days)**. Develop an initial prototype of your project and, similar to Project 3, publish it using GitHub pages. This prototype will be used by the course staff to provide feedback on your designs. It is expected that your project will not yet be in a "complete" state; however, by this point you should have the structure of your project laid out, rough prototypes of your main visualization(s) and interactions, and at least basic descriptive text. Each team should submit the URL for their project on Gradescope.

- **Feedback Meeting with Course Staff (sign ups open between 11/12-11/20)**. Each team will meet with a course staff member for 15 minutes to discuss your final project idea and receive feedback. See our course forum for the signup sheet URL. All project team members must be present at this meeting unless prior approval has been granted by the course staff.

- **Demo Video (Wed 12/02, 11:59pm, Can use slip days)**. You must produce a demo video (not to exceed 2 minutes in length) that introduces and explains your project. Your video can take the form of a narrated demo of your project, and may include additional content as you see fit. More information about preparing the video is available in the project deliverables section.

- **Deliverables (Wed 12/09, 11:59pm, No slip days allowed)**. Publish your final project web page and updated demo video. You may make final touches to your page after any feedback from our video session. More information about preparing the final deliverables is available in the project deliverables section.

- **Final Project Showcase (HDSI MPR, during your section's final exam slot)**. Section 001: Mon 12/07, 3:00–6:00pm. Section 002: Wed 12/09, 11:30am–2:30pm. Each slot is split into two 80-minute sessions; check the [showcase assignment sheet](https://docs.google.com/spreadsheets/d/1OaTLw4qCjXU1RfRCgvpk8FJfByZwXJuy2ADl1aXQvsQ/edit?usp=sharing) for your team's date and session. All students are required to attend their assigned session. See [Project Showcase](#project-showcase) below for the format.

## Project Deliverables

To complete your final project, you must provide two primary deliverables, both
due Wednesday 12/09, 11:59pm:

- A demonstration video (<= 2 minutes in length) that communicates your project goals and visualizations. This video can be similar to the demo video that you previously submitted but should be updated to reflect the final version of your website.
- An interactive web page that visualizes your chosen topic.

### Online Visualization

Your final project visualizations must be published on GitHub pages. For your visualizations you need to use D3.js. Keep your source code (HTML markup, visualization JavaScript code, etc.) in the top-level of your GitHub repo.

### Video Presentation

In addition to your interactive web page, each team must produce a short demonstration video (no longer than 2 minutes!) introducing your project. Your video must communicate the specific topic and goals of your project along with your visualization designs. We expect most videos will use a mixture of static slides and interactive screen capture with overlaid narration. You should show your web page as published on the web. We recommend minimizing text in favor of spoken narration, bringing more focus and screen space to your visualizations. The initial frame of your video should include your project name and the team members' names.

Be sure that your video communicates how your visualization designs enable a better understanding of your chosen data. Do not simply enumerate the various features you implemented: focus on what viewers can learn from your visualization(s).

Please carefully read the [video production guide][video] for details on how to design and record your video. Your videos should be in MPEG4 (.mp4, .m4v) format. Use appropriate compression to ensure your video file is not unnecessarily large. You will post videos online, so we encourage you to put your best face forward to the world!

Your demo video must be published on YouTube. In addition you must submit a URL linking to your video via Gradescope by Wed 12/02, 11:59pm. We will have a video showcase during our final lecture session.

{: .note}
Please do not enable the option for YouTube Kids while uploading the video as it can't be added to playlists.

[video]: ../video_guide/

## Rubric

### Grade Breakdown

The final project is worth 30% of your overall course grade:

| Component                   | Weight |
| --------------------------- | ------ |
| Proposal                    | 1%     |
| Initial Prototype           | 2%     |
| Demo Video                  | 7%     |
| Feedback Meeting            | 2%     |
| Final Deliverables          | 9%     |
| Project Showcase            | 9%     |
| **Total**                   | **30%** |

### Initial Prototype (due 11/18/2026)

- Webpage: 0.5 Point
- GitHub Repo: 0.5 Point
- Visualization: 1 Point
- Writeup: 1 Point

| Component         | Complete                                                                                                                                                                                                                      | Incomplete                                                                                                                 | Missing                                                 |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| **Webpage**       | The submitted URL leads to a web page. (+0.5 point)                                                                                                                                                                           |                                                                                                                            | The URL is missing or leads to a 404 error. (+0 points) |
| **Github Repo**   | The project has a public-facing GitHub repo. (+0.5 point)                                                                                                                                                                     |                                                                                                                            | No GitHub repo available. (+0 points)                   |
| **Visualization** | The page has at least 1 visualization on the screen with at least 1 working interaction. (+1 point)                                                                                                                           | The page has at least one visualization, but the visualization doesn’t have an interaction. (+0.5 point)                   | No visualization is working on the page. (+0 point)     |
| **Writeup**       | The web page writeup contains at least 4 sentences for each of the following questions (≥8 sentences total): 1. What have you done so far? 2. What will be the most challenging of your project to design and why? (+1 point) | The description answered one out of two questions, or didn’t provide at least 4 sentences for each question. (+0.5 points) | The description is missing. (+0 points)                 |

### Demo Video (due 12/02/2026)

The assignment is out of 10 points possible. Submissions that squarely meet the project requirements (Satisfactory column) will get 7/10 points.

| Component                            | Excellent                                                                                                                                                                                                                                                                 | Satisfactory                                                                                                                                                                                             | Not Satisfactory                                                                                            |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Video URL and Length**             |                                                                                                                                                                                                                                                                           | The video is uploaded as a public video on YouTube, and its length is 2 minutes or less. (+1 point)                                                                                                      | The submitted video URL is broken, or it goes substantially over 2 minutes. (+0.5 points)                   |
| **Hook**                             |                                                                                                                                                                                                                                                                           | The video opens with a hook – an interesting research question or attention-grabbing statement. (+1 point)                                                                                               | The video doesn’t open with a hook (e.g. it immediately starts describing the visualization). (+0.5 points) |
| **Motivation**                       | The video explains the motivation for your project – why do you think your visualization is better than other explanations? E.g. what does your visualization allow that other explorables don’t? (+2 points)                                                             | The video explains the motivation for your project but doesn’t explain what your project does better than other explanations. (+1 point)                                                                 | The video does not contain motivation for the project. (+0.5 points)                                        |
| **Explanation of the visualization** | The video clearly demonstrates all relevant features of the visualization, including its interactions and design choices. The video explains the most interesting features, surprising features, or most challenging features to implement. (+2.5 points)                 | The video clearly demonstrates all relevant features of the visualization, including its interactions and design choices, but doesn’t mention its most interesting or surprising features. (+1.5 points) | The explanation of the visualization does not sufficiently demonstrate its features. (+0.5 points)          |
| **Takeaways**                        | The video ends with an interesting takeaway and explains why your visualization demonstrates this takeaway effectively. What is the one thing that everyone should learn from your visualization? And why does your visualization succeed at explaining it? (+2.5 points) | The video ends with a takeaway message but the presentation could be improved (e.g. the takeaway isn’t surprising, or focuses too much on the implementation of the visualization). (+1.5 points)        | The video does not end with a takeaway message. (+0.5 points)                                               |
| **Viewing experience**               |                                                                                                                                                                                                                                                                           | The video is easy to view: all images are clearly visible and all text is legible. (+1 point)                                                                                                            | The video is difficult to view (e.g. some images and text are too small to see clearly). (+0.5 points)      |
| **Creativity and Originality**       | The submission exceeds the assignment requirements, with original insights or a particularly engaging presentation. (+1 bonus point)                                                                                                                                      | The submission meets the assignment requirements. (+0 points)                                                                                                                                            |                                                                                                             |

### Final Deliverables (due 12/09/2026)

The assignment is out of 20 points possible. Submissions that squarely meet the project requirements (Satisfactory column) will get 17/20 points.

| Component                                   | Excellent                                                                                                                                                                     | Satisfactory                                                                                                                                                                                                                                                            | Poor                                                                                                                                                                                                                                                                                    |
| ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Web page URL, video URL, and Repo**       |                                                                                                                                                                               | The web page is publicly viewable on GitHub pages, the project video is linked (or embedded) within the web page, and the repository is publicly available. (+1 point)                                                                                                  | The submitted web page URL, project video, or repository URL is broken. (+0 points)                                                                                                                                                                                                     |
| **Hook**                                    |                                                                                                                                                                               | The project opens with a hook – an interesting research question or attention-grabbing statement. (+1 point)                                                                                                                                                            | The project doesn’t open with a hook (e.g. it immediately shows a visualization without explanation). (+0 points)                                                                                                                                                                       |
| **Storytelling**                            | The project tells a compelling story. It follows the and-but-therefore structure and also incorporates elements of surprise, personalization, or emotion. (+3 points)         | The project tells a story – it follows the and-but-therefore structure. (+2 points)                                                                                                                                                                                     | The project does not tell a story (e.g. it doesn’t follow the and-but-therefore structure or something similar). (+1 point)                                                                                                                                                             |
| **Visual Encodings**                        | The project visualizations do not violate the expressiveness criteria and the design choices (marks and encoding channels) are clear, evocative, and effective. (+3 points)   | The project visualizations do not violate the expressiveness criteria, but another set of design choices (marks and encoding channels) could have been more effective (e.g. using the area visual channel instead of position when possible). (+2 points)               | The project visualizations violate the expressiveness criteria (e.g. heavy overplotting, encodings that imply incorrect readings, etc.), and these violations are not addressed using the available interactions (e.g. overplotting that cannot be filtered or zoomed into). (+1 point) |
| **Interaction**                             | The interactive elements of the project are polished, bug-free, and enable the reader to discover interesting patterns in the data or the concept being explored. (+3 points) | The interactive elements of the project are functional and enable the reader to discover interesting patterns, but a static plot (perhaps with a different encoding) could have conveyed the same information just as effectively. (+2 points)                          | The plot would have been substantially more effective as a static plot without the interaction; or, the interaction has major bugs that preclude use. (+1 point)                                                                                                                        |
| **Annotations**                             |                                                                                                                                                                               | The visualizations contain helpful annotations (e.g. text, coloring, shading) that draw attention to interesting findings. (+1 point)                                                                                                                                   | The visualizations contain no annotations. (+0 points)                                                                                                                                                                                                                                  |
| **Takeaways**                               |                                                                                                                                                                               | The project ends with an interesting takeaway and explains why your visualization demonstrates this takeaway effectively. What is the one thing that everyone should learn from your project? And why does your project succeed at explaining it? (+2 points)           | The project is missing a takeaway, or ends with a takeaway message but the presentation could be improved (e.g. the takeaway isn’t surprising, or focuses too much on the implementation of the visualization). (+1 point)                                                              |
| **Viewing experience**                      |                                                                                                                                                                               | The project is easy to view: all images are clearly visible and all text is legible on a typical laptop screen size. (+1 point)                                                                                                                                         | The project is difficult to view (e.g. some images and text are too small to see clearly). (+0 points)                                                                                                                                                                                  |
| **Video: URL and Length**                   |                                                                                                                                                                               | The video is uploaded as a public video on YouTube, and its length is 2 minutes or less. (+1 point)                                                                                                                                                                     | The submitted video URL is broken, or it goes substantially over 2 minutes. (+0.5 points)                                                                                                                                                                                               |
| **Video: Explanation of the visualization** |                                                                                                                                                                               | The video clearly demonstrates all relevant features of the visualization, including its interactions and design choices. The video explains the most interesting features, surprising features, or most challenging features to implement. (+2 points)                 | The explanation of the visualization doesn't mention its most interesting or surprising features, omits important features, or doesn't match up with the final version of the project. (+1 point)                                                                                       |
| **Video: Takeaways**                        |                                                                                                                                                                               | The video ends with an interesting takeaway and explains why your visualization demonstrates this takeaway effectively. What is the one thing that everyone should learn from your visualization? And why does your visualization succeed at explaining it? (+2 points) | The video ends with a takeaway message but the presentation could be improved (e.g. the takeaway isn’t surprising, or focuses too much on the implementation of the visualization), or does not end with a takeaway message at all. (+1 point)                                          |
| **Creativity and Originality**              | The submission exceeds the assignment requirements, with original insights or a particularly engaging presentation. (up to +1 bonus point)                                    | The submission meets the assignment requirements. (+0 points)                                                                                                                                                                                                           |                                                                                                                                                                                                                                                                                         |

### Project Showcase

**When and where:** HDSI MPR. Section 001: Mon 12/07, 3:00–6:00pm. Section 002: Wed 12/09, 11:30am–2:30pm.

Each 3-hour final exam slot is split into two 80-minute sessions, with a 10-minute
break in between. Check the [showcase assignment sheet](https://docs.google.com/spreadsheets/d/1OaTLw4qCjXU1RfRCgvpk8FJfByZwXJuy2ADl1aXQvsQ/edit?usp=sharing)
for your team number and which date and session your team is assigned to. If your
team has members from both sections, leave a comment in column L of the sheet
**by Thursday** to request a switch.

The showcase uses the same format as the Project 2.5 showcase:

- Some teams present while others listen and interact as the audience.
- At some point during your session, a TA or the professor will grade your presentation.
- At the start of your session, find the table with your team number.

**Talk format.** Each team has 9 minutes:

- Open with a pitch that sets the stage: what your visualization is about and why your team chose this dataset.
- Walk through your very first plot: what it shows, its visual encoding, and its takeaway (narrative).
- Leave at least 4 minutes for the audience to interact with your visualization and/or ask questions. Beyond that, you can allocate the time however you like.
- No scripts allowed. Every team member should speak.

**Grading.** The project showcase is worth 9% of your overall grade. It is out of
10 points possible. Teams that squarely meet the requirements (Satisfactory column)
will get 8/10 points. Attendance is graded individually; all other components are
graded per team.

| Component | Excellent | Satisfactory | Poor |
| --------- | --------- | ------------ | ---- |
| **Attendance** *(individual)* | | You are present for your team's entire graded presentation. (+2 points) | You are present for only part of your team's graded presentation. (+1 point) You are not present for your team's graded presentation. (+0 points) |
| **Pitch** | The pitch is engaging and clearly sets the stage: what the visualization is about, why the team chose this dataset, and why the audience should care. (+2 points) | The pitch explains what the visualization is about and why the team chose this dataset. (+1 point) | There is no pitch, or the team jumps straight into the visualization without context. (+0 points) |
| **First-plot walkthrough** | The team clearly explains the first plot: what it shows, its visual encoding (marks and channels), and its takeaway. The takeaway ties into a clear narrative. (+3 points) | The team explains what the first plot shows, its visual encoding, and its takeaway, but one part is unclear or rushed. (+2 points) | The walkthrough leaves out the plot's encoding or takeaway, or is hard to follow. (+1 point) |
| **Delivery** | | No script is used, and every team member speaks. (+1 point) | The team reads from a script, or not every member speaks. (+0 points) |
| **Time management** | | The talk fits in 9 minutes and leaves at least 4 minutes for the audience to interact with the visualization and/or ask questions. (+1 point) | The talk runs over, or leaves less than 4 minutes for audience interaction. (+0 points) |
| **Audience interaction** | | The live visualization works during the session, and the team answers audience questions thoughtfully. (+1 point) | The visualization doesn't work during the session, or the team can't answer basic questions about their project. (+0 points) |

### Team Citizenship Feedback Form (12/11/2026)

You will submit a team feedback form where you will assess the citizenship (not contributions!) of
your teammates and reflect on your group collaboration. This will be used to adjust final project scores according to [our citizenship grading policies](../team_grading_preview).

## Acknowledgements

The design of this assignment is largely based on similar assignment from Arvind
Satyanarayan from the Massachusetts Institute of Technology and Jeffrey Heer at
the University of Washington.
