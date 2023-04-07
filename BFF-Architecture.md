All architecture is based on GitHub Issues, we taken the issues from some groups and caching temporary on our services for what the next user don't need to make a request to GitHub API services.

These services is made only for web frontend render.  

## Listing several jobs from different repositories.

We need to get the issues from different repositories like (frontendbr, backend-br)
and cache this issues (transformed to a domain entity) on in-memory database to be used for the next 30 minutes.

It seems easy, but we also need to interact with these issue/job (reactions and comments), needing to update the issue in Github and update our entity in the cache for what the next user has to get the cache does not have a outdated entity (or user updates the page and interaction disappear).


### Interacting with a job (Comment/Reactions)

<img width="585" alt="image" src="https://user-images.githubusercontent.com/55254037/230641237-0aa37526-275e-4303-be47-531efad50255.png">

