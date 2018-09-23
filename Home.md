 the unix-and-shell-progtamming-16cs33 

NAME

getfacl - get file access control lists  


SYNOPSIS

getfacl [-aceEsRLPtpndvh] file ...

getfacl [-aceEsRLPtpndvh] -

 

DESCRIPTION

For each file, getfacl displays the file name, owner, the group, and the Access Control List (ACL). If a directory has a default ACL, getfacl also displays the default ACL. Non-directories cannot have default ACLs.


PERMISSIONS

Process with search access to a file (i.e., processes with read access to the containing directory of a file) are also granted read access to the file's ACLs. This is analogous to the permissions required for accessing the file mode.


 -c, --omit-header
Do not display the comment header (the first three lines of each file's output).

-e, --all-effective
Print all effective rights comments, even if identical to the rights defined by the ACL entry.

-E, --no-effective
Do not print effective rights comments.

-s, --skip-base
Skip files that only have the base ACL entries (owner, group, others).

-R, --recursive
List the ACLs of all files and directories recursively.


![](https://github.com/madhuraabhat0402/unix-and-shell-progtamming-16cs33/blob/master/Ubuntu%2064-bit-2018-09-23-21-50-42.png)