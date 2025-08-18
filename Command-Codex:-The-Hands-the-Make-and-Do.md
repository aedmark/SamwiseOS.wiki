### 📂 File and Directory Management

These are the set-builders and location scouts of SamwiseOS. They're the fundamental tools for creating, viewing, and managing the world your data lives in. Think of these as the core crew—reliable, always there, and doing the essential work. They are all **pure Python commands** that live in the kernel and interact directly with the Python-based `FileSystemManager`, ensuring that every file operation is secure, consistent, and by the book.

- **`ls`**, **`cd`**, **`mkdir`**, **`rmdir`**, **`touch`**, **`cp`**, **`mv`**, **`rename`**, **`rm`**, **`find`**, **`tree`**, **`du`**, **`df`**, **`ln`**, **`fsck`**
    

### 🧑‍🤝‍🧑 User and Group Management

This is the casting department. These commands manage the characters in our show—who they are, what groups they belong to, and what they're allowed to do on set. This is where all the security and permission drama happens. Like the file commands, these are **all secure Python commands** that directly interface with the `UserManager` and `GroupManager` in the kernel, forming the bedrock of the OS's robust security model.

- **`useradd`**, **`removeuser`**, **`passwd`**, **`usermod`**, **`groupadd`**, **`groupdel`**, **`groups`**, **`chown`**, **`chgrp`**, **`chmod`**, **`listusers`**, **`committee`**
    

### ⚙️ System and Session

This is the director's chair and the editing bay. These commands control the show's flow, manage who's in the scene, and handle the overall state of the production. This is where the **hybrid kernel shines**. Some commands (`ps`, `agenda`) are pure Python, while others (`reboot`, `kill`, `backup`) are Python scripts that validate a request and then return a special **`effect`** to the JavaScript frontend, telling it to perform an action that only the browser can do.

- **`login`**, **`logout`**, **`su`**, **`sudo`**, **`visudo`**, **`whoami`**, **`backup`**, **`reboot`**, **`reset`**, **`clearfs`**, **`ps`**, **`kill`**, **`agenda`**, **`sync`**, **`bg`**, **`fg`**, **`post_message`**, **`read_messages`**
    

### 🔀 Data Processing and Text Manipulation

This is the writer's room. This massive suite of commands is designed for chopping up, transforming, and analyzing text data. They are the workhorses of scripting and the heart of the classic command-line experience. Nearly all of these are **self-contained Python utilities** that read from standard input and write to standard output, making them perfect for building powerful one-liners with pipes (`|`).

- **`echo`**, **`cat`**, **`head`**, **`tail`**, **`grep`**, **`sort`**, **`uniq`**, **`wc`**, **`diff`**, **`patch`**, **`comm`**, **`awk`**, **`xargs`**, **`shuf`**, **`csplit`**, **`cut`**, **`base64`**, **`xor`**, **`cksum`**, **`bc`**, **`expr`**, **`nl`**, **`printscreen`**, **`sed`**, **`tr`**, **`zip`**, **`unzip`**, **`more`**, **`less`**
    

### 🚀 AI Integration

These are the big-budget special guest stars. These commands don't do the work themselves; they're the simple launchers for the advanced, graphical AI applications.

- **`gemini`**: Engage in a conversation with the core system AI, either in the terminal or by launching the graphical chat app.
    
- **`chidi`**: The AI-powered document and code analyst.
    
- **`remix`**: Synthesizes a new article from two source documents using AI.
    
- **`storyboard`**: Analyzes a whole project to create a narrative summary of its purpose.
    
- **`forge`**: The AI-powered tool for generating boilerplate code and other files.
    

### 🌐 Networking and I/O

This is the communications department, connecting our isolated film set to the outside world. These commands are the quintessential example of the **`effect` pattern**. The Python command validates the action, but then hands off the actual work—like opening a file dialog or making a network request—to the JavaScript frontend, which has direct access to the browser's APIs.

- **`upload`**: Uploads files from your local machine into SamwiseOS.
    
- **`export`**: Downloads a file from SamwiseOS to your local machine.
    
- **`nc`**: Netcat utility for peer-to-peer communication between SamwiseOS instances.
    
- **`netstat`**: Shows network status and connections.
    

### 📜 Shell and Environment

This is the script supervisor's toolkit. These commands help you configure your shell, get help when you're lost, and control the script's execution. It's a mix of simple Python commands that return text (`pwd`, `date`), session state managers (`alias`, `history`), and pure **`effect`** commands that interact with the frontend (`clear`, `beep`, `play`).

- **`alias`**, **`unalias`**, **`set`**, **`unset`**, **`history`**, **`help`**, **`man`**, **`clear`**, **`pwd`**, **`date`**, **`run`**, **`delay`**, **`beep`**, **`play`**

---

## Detailed Summaries

### 📂 File and Directory Management

These commands are the fundamental tools for creating, viewing, moving, and managing files and directories in the virtual file system. Every command in this section is a **pure Python script** that runs securely within the SamwiseOS kernel. They interface directly with the Python-based `FileSystemManager`, ensuring that all operations are consistent, secure, and respectful of the system's permissions model.

---

##### **`ls`: List Directory Contents**

---

The `ls` command is one of the most frequently used tools in SamwiseOS, providing users with the ability to inspect the contents of directories and get information about files.

- **What it does**: It lists files and directories, supporting a wide range of options to control sorting (`-t`, `-S`, `-r`), formatting (`-l`, `-1`), and filtering (`-a`, `-d`).
    
- **How it works**: The `ls.py` script is a masterclass in data formatting. It receives paths as arguments, fetches the corresponding nodes from the Python `FileSystemManager`, and then performs all sorting and filtering logic based on the provided flags. For the long listing format (`-l`), it meticulously builds the detailed permission strings, owner/group info, and formatted timestamps for each file. For the default view, it calculates column widths to create a clean, multi-column layout.
    
- **Why it works**: `ls` is a perfect example of a command that provides a rich, user-friendly interface on top of the kernel's core file system data. All the complex logic for sorting and formatting is encapsulated within this single Python script, giving users a powerful window into the file system.
    

##### **`cd`: Change Directory**

The `cd` command is the primary tool for navigating the SamwiseOS file system.

- **What it does**: It changes the shell's current working directory.
    
- **How it works**: This command is a perfect demonstration of the **hybrid kernel `effect` pattern**. The `cd.py` script does not change the directory itself. Instead, it performs all the crucial validation inside the Python kernel: it uses `FileSystemManager.validate_path` to ensure the target path exists, is a directory, and that the user has 'execute' permissions. If all checks pass, it returns an `effect` object: `{"effect": "change_directory", "path": "/new/path"}`. The JavaScript `CommandExecutor` then catches this effect and updates the session's current path on the frontend, which in turn triggers a prompt update.
    
- **Why it works**: This design is incredibly secure and clean. Critical state validation happens in the secure Python kernel, while the simple state _change_ happens on the JavaScript side, which is responsible for the UI. It prevents any possibility of an invalid state change.
    

##### **`mkdir`: Make Directory**

The `mkdir` command is a file system utility for creating new directories.

- **What it does**: It creates one or more directories at the specified paths. With the `-p` flag, it can create parent directories as needed.
    
- **How it works**: This is a pure kernel-side operation. The `mkdir.py` script calls the Python `FileSystemManager.create_directory` function. This single function handles all the logic, including recursively creating parent directories if the `-p` flag is present. It carefully checks permissions at each step to prevent unauthorized modifications.
    
- **Why it works**: By centralizing the creation logic within the `FileSystemManager`, the system guarantees that directories are always created correctly and securely. The `-p` flag is a powerful feature that simplifies scripting and setup tasks.
    

##### **`rmdir`: Remove Directory**

The `rmdir` command is a file system utility for safely removing empty directories.

- **What it does**: It deletes one or more directories, but only if they are completely empty.
    
- **How it works**: The `rmdir.py` script validates that the target path is a directory and that the user has permission to modify it. Its key safety check is inspecting the directory node's `children` object. If the object is not empty, the command fails with an error. Otherwise, it calls `FileSystemManager.remove` to delete the node.
    
- **Why it works**: `rmdir` provides a safe alternative to the more powerful `rm -r`. By strictly enforcing the "empty" rule within the Python kernel, it prevents users from accidentally deleting directories that contain important files.
    

##### **`touch`**: Create and Update Files

The `touch` command is a file system utility for updating the modification timestamps of files or creating new, empty files.

- **What it does**: For each file argument, it updates the `mtime` (modification time). If a file does not exist, it creates it as a new, empty file.
    
- **How it works**: This command leverages a shared Python utility, `time_utils.py`, to handle complex timestamp parsing for the `-d` (date) and `-t` (stamp) flags. After resolving the desired timestamp, the `touch.py` script iterates through its arguments. If a file exists, it updates the `mtime` property of its node. If not, it calls `FileSystemManager.write_file` with empty content to create it.
    
- **Why it works**: This demonstrates good code reuse within the kernel. The complex and reusable logic of parsing user-provided time specifications is handled by a central utility, keeping the `touch` command's own logic clean and focused on file system operations.
    

##### **`cp`**: Copy

The `cp` command is a fundamental utility for duplicating files and directories.

- **What it does**: It copies one or more source files/directories to a specified destination, supporting recursive directory copying (`-r`) and metadata preservation (`-p`).
    
- **How it works**: This is a complex, pure-Python operation. The `_copy_node_recursive` helper function within `cp.py` performs a deep copy of the source node and all its children. This means it creates entirely new node objects in memory rather than just referencing the old ones. The interactive (`-i`) mode uses the `confirm` effect pattern, where Python asks the JavaScript frontend to prompt the user for confirmation before overwriting a file.
    
- **Why it works**: The deep-copy approach is crucial for the integrity of the file system, ensuring that changes to a copied file don't affect the original. The use of the `confirm` effect for interactivity is a perfect example of the hybrid model, combining Python's powerful file manipulation with JavaScript's UI capabilities.
    

##### **`mv`**: Move

The `mv` command is a core utility for moving and renaming files and directories.

- **What it does**: It renames a source to a destination or moves one or more sources into a directory.
    
- **How it works**: Unlike `cp`, a move is an "atomic" operation within the Python kernel. The `mv.py` script calls `FileSystemManager.rename_node`. This function doesn't copy any data; it simply removes the node from the source directory's `children` object and adds it to the destination's `children` object, updating its name if necessary.
    
- **Why it works**: This operation is extremely efficient because no file content is being read or written. It's a simple and safe reorganization of the in-memory file system tree, all handled securely within the Python kernel.
    

##### **`rename`: Rename File**

The `rename` command provides a simplified, safer way to rename files.

- **What it does**: It renames a file, but only within its current directory.
    
- **How it works**: This is a wrapper around the same `FileSystemManager.rename_node` function that `mv` uses. However, `rename.py` adds an initial validation check to ensure that neither the source nor the destination paths contain a `/`, thereby preventing the file from being moved to a different directory.
    
- **Why it works**: It provides a user-friendly command that is less error-prone for the simple, common task of renaming a file, preventing accidental moves.
    

##### **`rm`**: Remove

The `rm` command is the utility for deleting files and directories.

- **What it does**: It removes files. With the `-r` (recursive) flag, it can also remove directories and all their contents.
    
- **How it works**: The `rm.py` script delegates the complex deletion logic to the Python `FileSystemManager.remove` function, which handles the recursive traversal and deletion of nodes. For safety, the interactive (`-i`) mode uses the `confirm` effect, asking the JavaScript frontend to prompt the user before proceeding with a deletion. The `-f` (force) flag tells the Python script to suppress this effect and any "file not found" errors.
    
- **Why it works**: `rm` is a powerful command made safe through its hybrid nature. The complex and dangerous task of recursive deletion is handled robustly in the Python kernel, while the crucial user confirmation step is handled by the JavaScript UI.
    

##### **`find`**: Find Files

The `find` command is a powerful utility for recursively searching the file system.

- **What it does**: It traverses a directory tree, evaluates a logical expression (e.g., `-name "*.txt"`, `-type d`) for each file, and performs an action on the results.
    
- **How it works**: The `find.py` script contains its own mini-language parser. It parses arguments like `-name`, `-type`, `-perm`, and `-o` into a structured list of predicate functions. It then walks the file system tree entirely within Python. For each file, it runs the predicates. If a file matches, it performs an action. The `-delete` action calls `FileSystemManager.remove`. The `-exec` action is an `effect`; `find.py` gathers all the shell commands that need to be run and returns them to the JavaScript `CommandExecutor` in a single `execute_commands` effect.
    
- **Why it works**: `find` is a prime example of a command with a complex internal engine. By parsing the expression into a function list, it can handle complex logical combinations. Its use of the `execute_commands` effect makes it an incredibly powerful tool for scripting and batch operations.
    

##### **`tree`**: Directory Tree

The `tree` command visualizes the directory structure in a hierarchical format.

- **What it does**: It recursively lists files and directories, using indentation and line-drawing characters to represent the tree structure.
    
- **How it works**: This is a classic example of a recursive algorithm implemented purely in Python. The `build_tree` function within `tree.py` walks the directory structure provided by the `FileSystemManager`. At each level of recursion, it intelligently manages a `prefix` string (`├──` , `└──` , `│` ) to draw the tree lines correctly.
    
- **Why it works**: It's an elegant and efficient way to visualize the hierarchical file system. The entire operation happens within the kernel, which simply returns the final formatted string to the UI for display.
    

##### **`du`**: Disk Usage

The `du` command estimates the space used by files and directories.

- **What it does**: It calculates and displays the disk usage of a set of files or directories, recursively for directories.
    
- **How it works**: The `du.py` script recursively calls the Python `FileSystemManager.calculate_node_size` function. This kernel function traverses the directory tree, summing up the content length of every file. The `du` command itself then handles formatting the output, including converting bytes to human-readable units (`-h`).
    
- **Why it works**: It provides a granular view of where disk space is being consumed by leveraging a powerful, centralized calculation function within the `FileSystemManager`.
    

##### **`df`**: Disk Free

The `df` command provides a summary of the disk space usage for the entire virtual file system.

- **What it does**: It displays the total size, used space, and available space for the file system.
    
- **How it works**: The `df.py` script gets its data from two sources within the Python kernel. It retrieves the total capacity from the `config` object passed into every command, and it calculates the total used space by calling `FileSystemManager.calculate_node_size` on the root (`/`) directory. It then performs the calculations and formatting itself.
    
- **Why it works**: It provides a high-level summary by cleanly interacting with the system's configuration and the file system manager's core utilities, all within the secure Python environment.
    

##### **`ln`: Create Links**

The `ln` command is a utility for creating symbolic links.

- **What it does**: It creates a new symbolic link that points to a `target` path.
    
- **How it works**: The `ln.py` script calls `FileSystemManager.ln`, which creates a special file system node with `type: 'symlink'`. This node doesn't contain content; instead, it stores the `target` path string. The magic happens in the `FileSystemManager.get_node` function itself, which is programmed to automatically follow these links when traversing the file system for other commands like `cat` or `cd`.
    
- **Why it works**: This is a powerful architectural choice. By handling the link-following logic centrally in the `FileSystemManager`, individual commands don't need to be aware that they are dealing with a link. The system just works, making symlinks a seamless and integrated feature.
    

##### **`fsck`: File System Check**

The `fsck` command is a diagnostic and repair tool for the virtual file system.

- **What it does**: It scans the entire file system to identify inconsistencies (like orphaned files or broken links) and can optionally repair them.
    
- **How it works**: This is a deeply integrated, pure-Python command. The `fsck.py` script calls `FileSystemManager.fsck`. This powerful kernel function traverses the entire file tree and cross-references it with data from the `UserManager` and `GroupManager` to check for inconsistencies like files owned by non-existent users. The `--repair` flag enables it to fix these issues directly.
    
- **Why it works**: `fsck` demonstrates the power of having all the core system managers (file system, users, groups) available in the same Python environment. It can perform complex, cross-cutting checks that would be impossible otherwise, ensuring the integrity of the entire OS state.