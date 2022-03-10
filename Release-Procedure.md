* Branch to release-x.y.z
* If a new version of python is out, make sure that both README.md and the trove classifiers mention it
* Change the release number in glymur/version.py, docs/source/conf.py, and setup.cfg.
* Update Changes.txt, it should match docs/source/whatsnew
* Update docs/source/conf.py copyright year if necessary
* Push to origin, check results of travis-ci and appveyor
* Tag the new release and push to origin.
* Verify that docs are building at readthedocs.org.  You must create a version for release-x.y.z first.
* Verify that release branch docs are the default
* Merge release branch to master, tag, push to master, push tags to master
* push to Pypi with **python -m build** and **twine upload dist/***
* Watch for a notification from github that the glymur feedstock has updated.  Merge the PR.