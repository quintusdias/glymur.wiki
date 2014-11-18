| Platform      | OS Version    | Python Version  | OpenJPEG Version  | glymur | test status |
| ------------- |:-------------:| ---------------:| -----------------:|-------:|--------:|
| Cygwin        | Win7          | 2.7             | ?                 | 0.7.3  | good    |
| Anaconda      | Win7          | 3.4             | none              | 0.7.3  | good    |
| Anaconda      | Win7          | 3.4             | 2.1.0             | 0.7.3  | good    |


* Make release branch, qualify on all platforms.
* Pylint on entire package should exceed 0.95.
* pep8 should be pass cleanly.
* Coverage should exceed 95%.
* Make release candidate, push to Pypi, qualify in virtual environment.
* Merge release branch to master, tag, push to master, push to Pypi.