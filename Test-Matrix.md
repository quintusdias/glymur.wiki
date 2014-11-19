| Platform      | OS Version         | Python  | OpenJPEG  | glymur  | test status |
| ------------- |:------------------:| -------:| ---------:|--------:|--------:|
| Cygwin        | Win7               | 2.7     | ?         | 982e70b | x       |
| Anaconda      | Win7               | 3.4     | none      | 982e70b | x       |
| Anaconda      | Win7               | 3.4     | 2.1.0     | 982e70b | x       |
| Anaconda      | Win7               | 2.7     | none      | 982e70b | x       |
| Anaconda      | Win7               | 2.7.7   | 2.1.0     | 982e70b | x       |
| System        | Linux Mint 17 x64  | 2.7.6   | 1.3.0     | 982e70b | x       |
| System        | Linux Mint 17 x64  | 2.7.6   | 2.1.0     | 982e70b | x       |
| System        | Linux Mint 17 x64  | 3.4.0   | 1.3.0     | 982e70b | x       |
| System        | Linux Mint 17 x64  | 3.4.0   | 2.1.0     | 982e70b | x       |
| System        | Linux Mint 17 x32  | 2.7.6   | None      | 982e70b | x       |
| System        | Linux Mint 17 x32  | 3.4.0   | None      | 982e70b | x       |
| System        | Ubuntu 14.04 x64   | 2.7.6   | 1.3.0     | 982e70b | x       |
| System        | Ubuntu 14.04 x64   | 3.4.0   | 1.3.0     | 982e70b | x       |
| Anaconda      | CentOS 6.6         | 3.4.1   | 1.3.0     | 982e70b | x       |
| Macports      | 10.6.8             | 3.4.2   | 1.5       | 982e70b | x       |
| Macports      | 10.6.8             | 3.4.2   | 2.1.0     | 982e70b | x       |
| Macports      | 10.6.8             | 2.7.8   | 1.5       | 982e70b | x       |
| Macports      | 10.6.8             | 2.7.8   | 2.1.0     | 982e70b | x       |
| Anaconda      | 10.6.8             | 3.4.1   | none      | 982e70b | x       |
| System        | Fedora 20 x64      | 2.7.5   | 1.5.1     | 982e70b | x       |
| System        | Fedora 20 x64      | 3.3.2   | 1.5.1     | 982e70b | x       |

* Make release branch, qualify on all platforms.
* Pylint on entire package should exceed 0.95.
* pep8 should be pass cleanly.
* Coverage should exceed 95%.
* Make release candidate, push to Pypi, qualify in virtual environment.
* Verify that docs are building at readthedocs
* Merge release branch to master, tag, push to master, push to Pypi.
* Verify that release branch docs are the default