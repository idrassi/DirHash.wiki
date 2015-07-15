## Welcome to DirHash

DirHash is a console program that computes the hash of a given directory content. Lexicographical order is used for browsing the directory hierarchy. Supported hashing algorithms are MD5, SHA-1, SHA-256, SHA-384 and SHA-512.

## Usage

DirHash can be invoked from the command like as follows:

    DirHash.exe DirectoryOrFilePath [HashAlgo] [-t ResultFileName] [-nowait] [-hashnames]

Possible values for HashAlgo (not case sensitive):
* MD5
* SHA1
* SHA256
* SHA384
* SHA512

If **HashAlgo** is not specified, SHA-1 is used by default.

**ResultFileName** specifies an optional text file where the result will be appended.

if **-nowait** is specified, program will exit immediately after displaying the hash result. Otherwise, it prompts user to hit a key before it exits.

if **-hashnames** is specified, the case sensitive names of the files and directories will be included in the hash computation. Otherwise, only files content is used.
