* Test on s390x before deciding to release
* Ensure that the docs build locally without error.
* Branch to release-x.y.z-rcX
* If a new version of python is out, make sure that both README.md and the trove classifiers mention it
* Change the release number in glymur/version.py, docs/source/conf.py, and pyproject.toml.
* Update Changes.txt, it should match docs/source/whatsnew
* Update docs/source/conf.py copyright year if necessary
* Tag the release
* Push to origin - release branch, check results of circleci, appveyor
* Verify that docs are building at readthedocs.org.  You must create a version for release-x.y.z first.
* Verify that release branch docs are the default
* Merge release branch to master, push to master
* push to Pypi with **python -m build**  and **twine upload -u token-with-dunderscores -p XXXXXX dist/***
* Watch for a notification from github that the glymur feedstock has updated.  Merge the PR.