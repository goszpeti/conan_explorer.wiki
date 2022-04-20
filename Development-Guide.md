# Releasing

This will provde a checklist how to finish a release a publish it pypi.

1. Check that a milestone with the version number exists
2. Check that all features have issues in the milestone and are closed
3. Check if docs need to be updated 
3. Check that the version info in the source is correct (setup.py)
4. Check that no open PRs exist for the version
5. Add a release with the Title <Version> - <Short description>
6. Add the description with a link to milestone: See [Closed issues in Milestone <version>](https://github.com/goszpeti/conan_app_launcher/milestone/<MILESTONEID>?closed=1)
7. Add tag in format v<Version>
8. On clicking create it will be relased on PYPI
9. Update next version progress link in README.md

* On update trigger the publishing workflow manually 

Beta Workflow:
* Mark the release as prelelase and use versioning like v<version>b<beta_version> in tag and source

# Create class diagram

❯ pyreverse -o pdf .\src\conan_app_launcher\
