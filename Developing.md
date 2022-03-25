# Developing on HACC

You will be able to use HACC as a nuget package without checking out the toplevel development repository, but should you choose to make changes locally or contribute to HACC, you'll want to do a recursive clone of the HACC.Development repository.

If you're on Windows, I ([@FreddieMercurial](https://github.com/FreddieMercurial)) highly recommend [Git for Windows](https://git-scm.com/downloads) which will give you a Git Bash available under Windows Terminal.

- Rider likes to put things under ~/RiderProjects/ (I think)
- Visual studio likes to put things under ~/source/repos
- [@FreddieMercurial](https://github.com/FreddieMercurial) likes to put things under /s (for source) due to long path name issues

1) Change into source directory
  - Git Bash:
    ```
    $ cd /c/s 
    ```

  - Linux:
    ```
    $ cd /s
    ```

2) Clone the repository
  ```
  $ git clone --recursive https://github.com/HACC-ers/HACC.Development
  $ cd HACC.Development
  $ ./setupKeybase.sh # sets up keybase remotes
  $ git submodule foreach git checkout main
  ```