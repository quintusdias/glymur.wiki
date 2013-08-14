| Platform      | OS Version    | Python Version  | OpenJPEG Version  | glymur | test status |
| ------------- |:-------------:| ---------------:| -----------------:|-------:|--------:|
| Mac OS X      | 10.6.8        | MacPorts 2.6.8  | 1.5.1, 2.0+       | 0.3.1  | 356/458 |
| Mac OS X      | 10.6.8        | MacPorts 2.6.8  | 1.5.1, 2.0.0      | 0.3.0  | 315/456 |
| Mac OS X      | 10.6.8        | MacPorts 2.7.5  | 1.5.1, 2.0+       | 0.3.1  | 381/463 |
| Mac OS X      | 10.6.8        | MacPorts 2.7.5  | 1.5.1, 2.0.0      | 0.3.0  | 340/461 |
| Mac OS X      | 10.6.8        | MacPorts 3.3.2  | 1.5.1, 2.0+       | 0.3.1  | 409/463 |
| Mac OS X      | 10.6.8        | MacPorts 3.3.2  | 1.5.1, 2.0.0      | 0.3.0  | 355/461 |
| Mac OS X      | 10.6.8        | 3.4.0a1         | 1.5.1, 2.0+       | 0.3.0  | two printing failures |
| Linux x86_64  | Fedora 19     | 3.3             | 1.5.1, 2.0+       | 0.3.0  | 407/461 |
| Linux i386    | Fedora 18     | 2.7             | 1.5.1             | 0.3.0  | 173/456 |
| Linux i386    | Fedora 17     | 2.7             | 1.4.0             | 0.3.0  | 171/456 |
| Linux i386    | CentOS 6.3    | 2.6             | 1.3.0             | 0.3.0  | 169/456 |
| Linux armv61  | Debian 7.1 (raspberry pi) | 2.7.3 | 1.3.0        | 0.3.0  | 171/456 |
| Windows i386  | XP            | WinPython 2.7   | 1.5.1, 2.0.0      | 0.3.0  | 267/455 |
| Windows i386  | XP            | WinPython 3.3.2 | 1.5.1, 2.0+       | 0.3.0  | 307/455 |

* Make release branch, qualify on all platforms.
* Pylint on entire package should exceed 0.95.
* pep8 should be pass cleanly.
* Coverage should exceed 95%.
* Make release candidate, push to Pypi, qualify in virtual environment.
* Merge release branch to master, tag, push to master, push to Pypi.