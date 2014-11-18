| Platform      | OS Version         | Python  | OpenJPEG  | glymur  | test status |
| ------------- |:------------------:| -------:| ---------:|--------:|--------:|
| Cygwin        | Win7               | 2.7     | ?         |         |         |
| Anaconda      | Win7               | 3.4     | none      | d03870c | x       |
| Anaconda      | Win7               | 3.4     | 2.1.0     | d03870c | x       |
| Anaconda      | Win7               | 2.7     | none      |         |         |
| Anaconda      | Win7               | 2.7     | 2.1.0     |         |         |
| System        | Linux Mint 17 x64  | 2.7.6   | 1.3.0     | d03870c | x       |
| System        | Linux Mint 17 x64  | 2.7.6   | 2.1.0     | d03870c | x       |
| System        | Linux Mint 17 x64  | 3.4.0   | 1.3.0     | d03870c | x       |
| System        | Linux Mint 17 x64  | 3.4.0   | 2.1.0     | d03870c | x       |
| System        | Linux Mint 17 x32  | 2.7.6   | None      | 982e70b | x       |
| System        | Linux Mint 17 x32  | 3.4.0   | None      | 982e70b | x       |
| System        | Ubuntu 14.04 x64   | 2.7.6   | 1.3.0     | d03870c | x       |
| System        | Ubuntu 14.04 x64   | 3.4.0   | 1.3.0     | d03870c | x       |
| Anaconda      | CentOS 6.6         | 3.4.1   | 1.3.0     | d03870c | x       |
| Macports      | 10.6.8             |         | 1.5       |         |         |
| Macports      | 10.6.8             |         | 2.1.0     |         |         |
| Anaconda      | 10.6.8             |         | none      |         |         |
| System        | Fedora 20 x64      | 2.7.5   | 1.5.1     | d03870c | x       |
| System        | Fedora 20 x64      | 3.3.2   | 1.5.1     | d03870c | x       |

* Make release branch, qualify on all platforms.
* Pylint on entire package should exceed 0.95.
* pep8 should be pass cleanly.
* Coverage should exceed 95%.
* Make release candidate, push to Pypi, qualify in virtual environment.
* Merge release branch to master, tag, push to master, push to Pypi.