# Welcome to the pygtftk wiki!


## For developpers

For git hubflow usage see 'https://datasift.github.io/gitflow/GitFlowForGitHub.html'.

### Creating a release

Example with release 0.9.0

- Start a new release from develop branch (git hf release start 0.9.0).
- Change the release name in pygtftk/version.py
- Change the release name in doc/manual/source/conf.py
- test.
- build doc.
- Commit your changes.
- Publish the release using "git hf release finish 0.9.0"
- On the github page. Delete the tag. 
- Create the tag through the gitub interface.


### Hotfix

A special case of branch starting from master with modifications not to be directly included in develop branch (but upon merge with master).

- git hf hotfix start "0.9.1"
- git hf hotfix finish "0.9.1"



