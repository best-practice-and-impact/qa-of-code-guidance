# Project Documentation

Documentation for your project helps create a resource that will help future users navigate and understand the project in front of them.
While the project might make sense to you and easy to navigate and run, a person without your experience and knowledge might have a very different experience. 
The documentation left behind is a way to share that knowledge and experience.

Not every project is the same and while the README is needed in every repo,
you might not need all the documents outlined below.

As long as you can provide the necessary information for a person to set up, run, and update the coding project you have left them, 
then it can be in as many or few documents you want.

Below are some the standards to help guide your decision (both advanced and basic).

For more details check the [project documentation][book/project_documentation.md] page.


## Minimum Standards

By ensuring these steps you are ensuring you are hitting the standard requirements for effective project documentation:

- Create a README document (within the project repo), as this is industry standard makes it easy people to find the correct information about the project
- The README should contain a basic 'How to...' guide, leading a new user on what to do run the code include set up and any installation advice (such as installing .venv)
- You should also include guidance to users who might want to make their own changes.
  This could include details about design philosophy or even areas that be problematic to update.
- Explaining the validation and verification steps you use. This helps reassure the user (and reader) what you are doing to keep the results accurate and reproducable.
- Finally explaining who does/did what in the project makes it easier for questions to go to the right person.
  This is also why you should include a succession plan, but this doesn't neccessarily be located in the repo.

## Advanced Techniques 

More advanced techniques can also be used such as:
- While we have already discussed about validation and verification, it might be more useful to create a dedicated section about contributing to the project.
  The extra details will explain the process on timelines and generic tests that need to be passed before a contribution will be accepted.
  This will help any contributors understand what to expect and ensure the correct process is followed.
- Some features and packages can even be set up to help with documenting your project.
  It’s important to decide at the beginning of the project to use these so that correct process are kept.
  For example, you could use a package such as sphinx, which can pull doc strings from functions and then publishes to a live document,
  as a sort of dictionary for your code base. This file could hosted on either GitHub using GitHub Pages or using readthedocs service.
  This makes documentation automatic and simpler but does require some set up at the beginning of a project.


