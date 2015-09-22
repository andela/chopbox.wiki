# Pivotal Tracker
We are working from Pivotal Tracker to build our story-based project. This allows the team to collaborate and react to real-world changes instantly.

## Pivotal Workflow
1. From the current available stories in the 'icebox', you find one you want to work on and notify the Project Manager about it or request the Project Manager assigns one or suggest a story to be added to the Project Manager and add it to the 'icebox'.
2. When you are ready to begin work on this story, click on the `Start` button.
3. Update your local repo and create a local branch off of the staging branch
`$ git checkout -b feature/{your-feature}`.
4. When you are done with this story, make sure the commit you push has the following in the body of the comment `[Finishes #ID]` where ID is the pivotal story id. However, **if the story is not completed**, you can still reference the story by having `[Fixing #ID]` as part of your commit body, e.g. `[Fixing #102831916] Added Images Directory`. NB: Also see the [Commit Messages](https://github.com/andela/chopbox/wiki/Git-and-Github#commit-messages) Section.