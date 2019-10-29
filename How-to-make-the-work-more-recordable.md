When looking back, it is hard to figure out how the project was grown out from scratch:

* Git commit history could be one source of true, but most of the commit message is not well written.
* Each of the commit is not think ahead of time so that several different things maybe mixed together into one commit.
* Informations of the decision making are spited around other softwares. E.g. Developer may have a notebook to keep important information, and the group may use Jira to tracking the progress of the whole group, google docs maybe used as RFC for develop larger features. 

The goal of this task is research the current available softwares and define a standard process by applying different softwares together, and maintain a recordable work flow. So that when we look back, it is clear what/how things is done at any stage of the project.

## Current Standards To Follow

### 1. Leverage Github Project as the core of the process

* Create a todo for each actionable item
* Append proper result link when the task is one, start with the keyword: `Fix: `
    * Code changes, associate a commit hash or pull request link
    * Documents, associate with a link
* For external docs, add a link
* Avoid duplicate information, store everything on Github under the repository. E.g. Currently the todos and this article are in both Github and Evernote, they should be moved to Github Project and Github Wiki separately.

### 2. Write Better Commit Message

Each of the commit needs to have a clear commit message, and each commit should accomplish just ONE task instead of MANY.

### 3. Use bitly.com to shorten the URLs whenever necessary, if an article is has a short Url, put it in from of the content.
