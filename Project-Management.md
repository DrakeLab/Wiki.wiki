Page Editor: [@paigemiller](https://github.com/paigemiller)  
To request edits to this page, open an issue, and tag @paigemiller
***

This page covers project structure, collaboration, and version control systems. 

Come here when beginning a new project for steps to set up folder directory structure, use electronic collaboration, and setting up version control, a system for managing projects over time.

***

# Getting a computational project started

Once you have a computational project in mind, you will be asked to write a modeling project [protocol](https://github.com/DrakeLab/Wiki/tree/master/lab-docs/project-protocols). The goal of the protocols is to write exactly what you plan to do and why. This includes a short but succinct background paragraph of the context of the study, a description of method of data collection/study design, any external data sources, and a checklist of things that need to be done (and when). Once you and the co-authors agree on the project's protocol, it shouldn't be changed much. If you do change it, make sure to document why at the end of the document. As you are filling out the protocol take note of what methods, software, or data you will need. Some code will need to be written yourself but there are a lot of resources online (GitHub, SourceForge, CRAN) that may be helpful. Also, don't forget to ask other members of the Lab of OSE community! 

If you are looking for more data sources, check out this list that Drake Lab members have found useful in the past: 

* Ecology and Environmental Science Databases: http://libguides.adelaide.edu.au/ecology/databases
* Project Tycho -- take note of how clean specific data are (in the past, we've noticed some oddities with cumulative/incidence data, missing data, wrong data)
* CDC Influenza Data
* WHO

# Setting up a neat project/folder directory

A [good project layout](https://swcarpentry.github.io/r-novice-gapminder/02-project-intro/) will ultimately make your life easier:

* Ensures the integrity of data
* Makes it simpler to share your code with someone else (a lab-mate, collaborator, or supervisor)
* Allows you to easily upload your code with your manuscript submission
* Makes it easier to pick the project back up after a break

See [here](https://swcarpentry.github.io/r-novice-gapminder/02-project-intro/) for tips on doing this in R with Rmd. Here are more specific [tips](http://www.asianefficiency.com/organization/organizing-files-folders-documents/) for organizing files on your computer including for starting project directories. If you'd like to clone a Github repo to get started, you can visit [here](https://github.com/Reproducible-Science-Curriculum/rr-init) or [here](https://github.com/thejunglejane/research-template). Below is a basic framework for how might think about organizing files on your computer:

![Directory](https://github.com/DrakeLab/Wiki/tree/master/lab-docs/project-directory.png)

# Get ready to learn a Version Control System, especially if the project requires collaboration

Understand the capabilities of version control and how it can help you in your everyday work and how it can make collaborative work less painful. For that, we recommend watching this introductory video from the software carpentry course. http://software-carpentry.org/4_0/vc/intro.html. 

We typically use Git & GitHub in the Drake Lab. Good links to learn how to use Git are:
* Git Immersion: ‘A guided tour that walks through the fundamentals of git, inspired by the premise that to know a thing is to do it.’: www.http://gitimmersion.com/
* A Visual Git Reference: ‘This page gives brief, visual reference for the most common
commands in git.’: http://marklodato.github.com/visual-git-guide/index-en.html

# Communication & task management

* Email for anything you may want to be able to refer back to over a longer period of time 
* Slack for more immediate communication about projects (mobile & desktop app) that may not be as important to refer back to over a longer period of time
* We would like to try Trello for task management. This app allows grouping and assigning tasks. It is possible to integrate Trello with slack. We will update this item if Drake Lab members successfully implement a task management system. 

# Sharing your dissertation research

Once projects are published or you leave the lab, we would like to save it within the DrakeLab GitHub (public or private?). Before then, most grad students keep their research private. The lab has also used figshare/dryad for permanent deposition of research/data rather than just making GitHub repos public. Doing so makes sure what you publish is cleaner and doesn’t have info that you may not want everyone to be able to see (such as rejected journal submissions/protocols/etc).

# More resources 

* http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003506