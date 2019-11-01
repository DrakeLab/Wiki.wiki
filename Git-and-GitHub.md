# Creating a GitHub Repository for your Drake Lab Project

- Log in to GitHub. 
- Click on the "New" button. <img src="https://github.com/DrakeLab/Wiki/blob/master/images/newrepo.png" height="20" ></img>
- Select `DrakeLab` or `project-aero` as the owner.
- Enter a repository name following our [project naming conventions](Drake-Lab-Project-Policy#project-naming-conventions).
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


## Managing figures files in git

If exported figures are included in a git repository, the exported images should be tracked with [git-lfs](https://git-lfs.github.com/) (Git Large File Storage). "Git Large File Storage (LFS) replaces large files such as audio samples, videos, datasets, and graphics with text pointers inside Git, while storing the file contents on a remote server like GitHub.com or GitHub Enterprise." Follow the [instructions](https://git-lfs.github.com/) to install git-lfs, add lfs to your repository, and specify which file types or folders to track with lfs.  Thereafter, lfs works invisibly and you simply commit and push changes as usual.   Note: git-lfs is useful for tracking large data files as well as graphics. 