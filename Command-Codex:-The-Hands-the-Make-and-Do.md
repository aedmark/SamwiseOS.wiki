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