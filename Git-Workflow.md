> To make things simple and encourage newer developers to start contributing, we use a very simple Git workflow: *Single Branch Clones*. Every contributor working from a "clone" of the Github repository on their local machine - all committing changes to the same "branch" of the git repo.

Git workflows can get complicated, which can easily discourage or delay developers newer to distributed versioning systems (like Git) from contributing. We implement a very rudimentary Git workflow: `Single Branch Clones`. Sure it limits some options of advanced versioning tactics, but is demands much less learning to get started.

The steps for a `Single Branch Clone` workflow on Github are easy:
1. Clone the repo to your local machine from Github
2. Test and commit changes locally.
3. Push your clone's changes to Github

***

_The above works, but is bad working practice._

Because several people are working on the same repo at once, create a branch for new features and bug fixes whenever possible. Working on branches makes reverting commits and pull requests much easier when something goes wrong. 

## Building locally, pushing to dev

* Create a new branch: `git checkout -b caryl-feature-name`
* Run grunt to compile local/dev build: `grunt default`
* Commit as you go!
  * `git status` to see changes to be staged
  * `git commit -am "concise message"` 
* When you need to push upstream, push your branch to the `ualibweb/roots-ualib` repo with `git push origin caryl-feature-name`
* When ready to merge branch to dev, create a pull request to **dev** (need to change the request location dropdown on the pull request screen) to see changes on `wwwdev2` server
* Merge the pull request
* Once merged, delete the branch:
  * Manually delete from github: click `[number] branches` in the submenu of the repo, then click the red trash can icon next to your now-defunct branch
  * On your machine: `git branch -d caryl-feature-name`

## Ready to go live? Pull request checklist ✅ 

* Make sure links and images point to live server (i.e. no `wwwdev2` links/images)
* Run `grunt live-build` to build minified files
* Push to dev `git push origin master`
* Create pull request to `ualib-deploy`
* Let Steven know so he can merge 

