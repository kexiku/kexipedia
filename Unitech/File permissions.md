*File permissions* is a core to the security model in [[Linux]] systems.

They define who can read, modify, or run files and directories, ensuring only authorized users can access sensitive data.

Every file or directory has three types of permissions:

- **Read (r):** View the file or a directory content
- **Write (w):** Modify a file or change files in a directory
- **Execute (x):** Execute a file or enter a directory

Those permissions are assigned to three categories of users:

- **User:** One who created the file
- **Group:** Users belonging to a shared group
- **Others:** Everyone else on the system

> [!tip]
> Use the `ls` command with `-l` flag to view the permissions set for the files and directories

## 🔒 Usage

You can use [[chmod]] command to change a file's permissions.

![[fb1a898a-8440-430e-8ffa-3612d0555e6f_1768x1288.png]]





---

<small>Sources:</small>
<small>• https://wiki.archlinux.org/title/File_permissions_and_attributes</small>
