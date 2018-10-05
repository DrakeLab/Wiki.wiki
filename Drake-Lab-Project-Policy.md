Page Editor: [@allopole](https://github.com/allopole)  
To request edits to this page, open an issue, and tag @allopole
***

This page covers policy concerning naming, archiving and tracking of all projects done in Drake Lab. 

Come here first when beginning a new project of any kind.  Includes steps to set up project repository.

Additional information on setting up a computation project can be found on [this page](https://github.com/DrakeLab/Wiki/wiki/Project-Management).

***

# Drake Lab Project Policy discussion 

### Needs/Goals :

- backup
- archive complete projects
- manage open projects
- track all projects in the lab
- reproducibility
- inspect all relevant docs including ones not part of workflow
- navigable across projects
	- naming convention. not folders
- keep full curated history of project. deadends etc.
- encourage use of tags. Not required. So need a tag system.
- curated TOC
- statement about IP. Dissertation owned by UGA. Licensed to student not other way round.

### Constraints

- not all info public
- git and non-git
- some large datasets
	- git lfs or non-local storage.
- mix of public/private docs within one project
	- answered by separating Product from Project.  Project is private, Product can be public.


### Questions

- **Is there a limit on number of GitHub repos?**  
No. Academic organizations and paid plans can have unlimited number of private repos.

- **Can we mirror a whole GitHub organization locally as a backup solution?**  
Yes, with a third party tool. See for example: <https://github.com/josegonzalez/python-github-backup>. This would require a local server and someone with code-savvy to be in charge of regular backups.

- **Can we have a curated TOC?***
Yes. This can be built in R using the `ghql` package to access the GitHub API (v. 4).  We can create a dataframe of repos and their metadata and use that to build whatever we want. This can also be used to track things in a simple way.  A curated list would require pulling in the repo "Topics" as well.

- **When we "fork" or spinoff a project into a new project, do we need a proper "git fork" that preserves the history of the previous project, or do we just create a new empty repo with a related name?**

- **How do we handle grant requirement conflicts / lab conflicts / NDAs, etc.**  
   - If, for example, it's a CDC project that you happen to be working on here, that's not a "Drake Lab Project" and need not be on drake lab GH.
   - Proprietary data or other material can be stored outside the repo and referenced in the repo.
   - If we do require that certain Drake Lab Project repositories can only be seen by certain lab members, that will require that we change the roll of all member of the DrakeLab and Project-Aero organizations to "member" from "owner". The default repository permissions for organization members would have to be set to "write" instead of "admin" or "owner", which would hamper some things. Any organization "owners" or members with "admin" privileges could still see everything, though.  In that case, maybe best practice would be to isolate protected data outside of DrakeLab Github.  
   - This is unresolved, but there was some suggestion of moving to Members/Teams model with granular permissions. Tradeoff is ease of use vs robustness.

- **What about non-sequential / parallel projects?**
   - can be done with addenda to protocol  
   - possibly have one top-level protocol/readme that points to protocols for different components of the project?
   - Or, spin off project (it's reasonable to have multiple projects with same goal).
- **What do we do with projects currently on google sites?**
   - For now, only new projects need be put on github  
   - Eventually, we could have an empty repo on github with only a readme that points to the google sites folder.  
- **What do we do with projects already on the DrakeLab or Project-Aero github org?**  
   - If they are private repositories, they should eventually be renamed according to the [naming conventions](#project-naming-conventions), and the full name entered in Description, and topics added.  



---

# Drake Lab Project Policy - _**DRAFT**_

## Definitions

**Project:** A collection of all the documents, data and code related to an intended *product.*

**Product:** The outcome of a **project**. Product may be a paper, dissertation chapter, website, software package, or a collection of these intended to be released together. 

## What is a *Drake Lab* Project?

Any individual or team research or work done at UGA resulting in or intended to result in a **product**.  

This includes but is not limited to:

- Dissertation (typically each chapter should be a separate Project.)
- Sponsored student projects
- Grant-funded research

_**Note about Intellectual Property:** All intellectual work done at UGA or as part of your work as a student or employee of UGA is the intellectual property of UGA. (See [UGA IP Policy](https://research.uga.edu/documents/intellectual-property/).) UGA (Drake Lab) can license use of the material you create here to you if you leave UGA._

## What is NOT a Drake Lab Project?

- personal documents (letters to editor, peer reviews, opinions, etc.)
- proposals
- presentations (those go on presentation database - put on wiki)
- any task or thing without a **protocol**.  If you can't write up a plan for it, it isn't a **project**.

_**Note:** GitHub has a concept called "Projects" which should not be confused with our definition of a project. GitHub's "projects" are a way to manage tasks **within a repository**. In our usage, the Drake Lab Project **is the repository**._

## Elements of a Project

A **Project** has the following elements:

- **protocol (required):** A written plan. All projects must have a protocol, not just experimental projects. Link to Drake Lab protocol templates are [here](https://github.com/DrakeLab/Wiki/tree/master/lab-docs/project-protocols). The protocol document may be a pdf file or a file called `README.md`, which will then be automatically displayed on the main page of the GitHub repository for the project.

- **README.md:** If your protocol document is not called `README.md`, you should include a separate `README.md` which includes at minimum the full project name, originator, collaborators and the name of the **protocol** file. `README.md` is displayed on the main page of the GitHub repository for the project. 

- **required metadata**
	- **name:** A full, descriptive name
		- Include in **protocol** and **README.md**
		- Enter in the `Description` field when [creating your GitHub repository](#Instructions-for-creating-a-gitHub-repository).
	- **abbreviated name**: see [naming conventions](#project-naming-conventions)

		- Enter in the `Repository name` field when [creating your GitHub repository](#Instructions-for-creating-a-gitHub-repository).
	
	- **originator:** one person, with contact info
		- Include in **protocol** and **README.md**
	
	- **collaborators** (for team projects)
		- Include in **protocol** and **README.md**

- **data**

- **code**

- **documents**: Any other written material related to the project.

- **Product or Intended Product**: A collection of **one or more** related products such as:   
	- a data archive (dryad, etc.)
	- a paper  
	- a website
	- software

- **topic tags (optional):** topic tags can be added on GitHub to help people search for your project. See [instructions](#add-optional-topic-tags)

_**Note:** Other than the requirement that a README.md be present at the top level, there is no particular requirement as to the directory structure of the project._

## Project Repositories 

### Where do I keep my project?

Every Drake Lab Project must be set up as a repository on [GitHub](https://github.com/) under a Drake Lab organization.

Currently, these are:  

- Drake Lab: <https://github.com/DrakeLab>
- Project AERO: <https://github.com/Project-Aero>

### Does it have to be a GIT Repository?

**No, not exactly.** You don't have to use Git on your own computer to manage your project.  You can simply [create a repository](#Instructions-for-creating-a-gitHub-repository) online at <https://github.com/DrakeLab> or another Drake Lab GitHub organization, then manually upload project files to it using these instructions:

<https://help.github.com/articles/adding-a-file-to-a-repository/>

**However, if your project involves any code,** you should create a git repository for your project, either in R Studio or on the command line.  The GitHub copy of the repository should be the "origin", and you should  push your changes from your local copy of the repository, where you do your work, to the GitHub copy.

### When do I create the GitHub repository for the Project?

As soon as your project exists, meaning as soon as you have written the **protocol**.  You should write the protocol as soon as you have a plan.

If you are not managing your project with Git, then you should at least create an empty repository on GitHub and upload your **Protocol**.  The remaining files can be uploaded periodically or no later than at end of project before the final **Product** is released.

### When is the project complete/over? 

A **project** is considered over when the product has been produced.

Projects which continue after a product has been produced should be spun off or [forked](https://help.github.com/articles/fork-a-repo/) into a new project with a new intended product and a new (related) name. 

Example: `drake-extinctionGeometry1` –> `drake-extinctionGeometry2`

For example, a second paper arising out of the same research should be part of a new project forked from the original project.

### Project Naming Conventions

All new projects should be named using the following conventions.  Existing Drake Lab repositories may be renamed in the future.  If you are transferring your repository over to a Drake Lab GitHub organization, you should also rename it following these conventions.

<mark style="background-color:red;">This naming convention may still need some thinking/more examples: • how to label lab projects vs small group projects vs aero projects.</mark>

| | naming template | examples |
| --- | --- | --- |
| Individual Projects: | `surname-description` | `drake-extinctionGeometry1`<br>`evans-zika-vectors` |
| Team Projects: | `projectname-description`<br>`drakelab-description` | `aero-spatialSimulation`<br>`drakelab-smallpox-eradication-visualization` |

### Instructions for creating a GitHub Repository

- Log in to GitHub. 
- Click on the "New" button. <img src="https://github.com/DrakeLab/Wiki/blob/master/images/newrepo.png" height="20" ></img>
- Select `DrakeLab` or `project-aero` as the owner.  
- Enter a repository name following our [project naming conventions](#project-naming-conventions).
- Enter the full project name as the Description.
- Select `Private`
- Leave `Initialize this repository with a README` unchecked if you will be add your **protocol** as `REAMDE.md` later.
- Leave `Add .gitignore: None`  `Add a license` for now. You can add these later if you need them.  
- click `Create Repository`

> ![](https://github.com/DrakeLab/Wiki/blob/master/images/createrepo.png)

#### Add Optional Topic Tags

After you have created your repository, you may add Topic Tags to help people search for your project by topic.  To add topics, click on `manage topics` under the description:

> ![](https://github.com/DrakeLab/Wiki/blob/master/images/topics.png)

...

> ![](https://github.com/DrakeLab/Wiki/blob/master/images/topictags.png)

**List of suggested topics:**

- ews  
- zika  
- malaria  
- simulation  
- _**need a curated list of tags**_