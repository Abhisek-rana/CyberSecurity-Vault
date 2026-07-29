# Text Manipulation, Piping, & Redirection 📜⚡

When you use Linux, especially in penetration testing (VAPT), you will rarely have a graphical user interface (GUI) or a mouse. You will interact with massive amounts of text—log files, system outputs, and network scans. 

You cannot read thousands of lines of text manually. You must learn how to manipulate text using the Linux terminal to filter out the noise and find exactly what you need.

---

## 1. File Descriptors (0, 1, and 2) 

To understand redirection, you first need to understand how Linux handles data. In Linux, every process has three default "channels" or "streams" to communicate. We call these **File Descriptors**:

* **`0` (STDIN - Standard Input):** How data goes *into* a command. Usually, this is whatever you type on your keyboard.
* **`1` (STDOUT - Standard Output):** How data comes *out* of a command. This is the successful result you see printed on your screen.
* **`2` (STDERR - Standard Error):** How *error messages* come out. If a command fails, the error message uses this channel.

---

## 2. Redirection (`>`, `>>`, and `2>`)

Redirection allows you to take data from these channels and send it somewhere else, like into a file instead of your screen.

### Overwriting Output (`>`)
The `>` symbol takes the Standard Output (1) of a command and puts it into a file. **Warning: This deletes any existing content in the file.**
* **Example:** `echo "Hello World" > greetings.txt`
  *(This creates `greetings.txt` and writes "Hello World" inside it.)*

### Appending Output (`>>`)
The `>>` symbol also takes the output and puts it into a file, but it **adds** it to the bottom of the file without deleting the old text.
* **Example:** `echo "Goodbye" >> greetings.txt`
  *(Now the file contains "Hello World" on line 1, and "Goodbye" on line 2.)*

### Handling Errors (`2>`)
Sometimes, a command generates too many errors, clogging up your screen. You can redirect just the errors (channel 2).
* **The Black Hole (`/dev/null`):** This is a special file in Linux that destroys anything sent to it. It is the system's trash can.
* **Example:** `find / -name "secret.txt" 2> /dev/null`
  *(This searches the entire computer for "secret.txt". It will hide all the "Permission Denied" errors by throwing them in the trash, showing you only the successful finds.)*

### Combining Output and Errors (`2>&1`)
Sometimes you want both your successful output and your errors to go to the exact same place (very common in reverse shells).
* **Concept:** Send channel `2` (Errors) `>` (to) `&1` (the same destination as channel 1).
* **Example:** `ls -la /root > output.txt 2>&1`
  *(Whether the command succeeds or fails, the result goes into `output.txt`.)*

---

## 3. Piping (`|`) - The Conveyor Belt

If Redirection is about saving output to files, **Piping** is about sending output to *other commands*. 

Think of the Pipe (`|`) as a factory conveyor belt. It takes the **STDOUT** (output) of the command on the left, and feeds it directly as the **STDIN** (input) to the command on the right.

* **Basic Example:** `ls -la | less`
  *(If a folder has 1,000 files, `ls -la` will flood your screen. The pipe takes that massive list and sends it to `less`, which lets you scroll through it one page at a time.)*
* **Chaining Pipes:** You can use as many pipes as you want! 
  `Command A | Command B | Command C | Command D`

---

## 4. The Power Trio: `grep`, `awk`, and `sed`

These three commands are your best friends. They are built to process text coming through a pipe.

### A. `grep` (The Highlighter/Filter)
`grep` searches through text and only prints the lines that match a specific word or pattern. 
* **Find a word:** `cat /var/log/auth.log | grep "Failed password"`
  *(Only shows you lines where someone failed to log in.)*
* **Case-Insensitive (`-i`):** `cat file.txt | grep -i "error"`
  *(Finds "error", "ERROR", and "Error".)*
* **Invert Match (`-v`):** `cat file.txt | grep -v "debug"`
  *(Shows you everything EXCEPT the lines containing the word "debug".)*

### B. `awk` (The Column Extractor)
While `grep` filters *rows*, `awk` extracts *columns*. By default, `awk` looks at a line of text, sees the spaces, and separates the text into numbered columns (`$1`, `$2`, `$3`, etc.).
* **Example Output of `ls -l`:** 
  `-rw-r--r-- 1 root root 1045 May 10 14:00 secret.txt`
* **Using `awk`:** `ls -l | awk '{print $9}'`
  *(This tells `awk` to print the 9th column. In the line above, the 9th column is the file name: `secret.txt`.)*

### C. `sed` (The Stream Editor)
`sed` is used to automatically find and replace text without opening a text editor.
* **Syntax:** `sed 's/old_word/new_word/g'`
  * `s` stands for substitute.
  * `g` stands for global (replace every instance on the line, not just the first one).
* **Example:** `echo "I love Windows" | sed 's/Windows/Linux/g'`
  *(This will output: "I love Linux".)*

---

## 5. Sorting and Counting (`sort` and `uniq`)

When extracting data (like a list of IP addresses), you often want to organize it and see if there are duplicates.

* **`sort`:** Sorts the data alphabetically or numerically.
* **`uniq`:** Removes duplicate lines. **Crucial Rule:** `uniq` only compares lines that are right next to each other. Therefore, *you must always use `sort` before using `uniq`.*
* **`uniq -c`:** Removes duplicates but adds a count of how many times that duplicate appeared.

---

## 6. Real-World VAPT Pipeline (Step-by-Step)

Let's build a complex command to see how this all connects. Imagine you have a web server log (`access.log`) and you want to find out which IP address is attacking you by hitting the server the most times.

**Step 1: Read the file**

``` bash
cat access.log
```

_(Result: Thousands of messy log lines.)_

**Step 2: Extract just the IP addresses** (Assuming the IP is the 1st column)


```Bash
cat access.log | awk '{print $1}'
```

_(Result: A massive, unsorted list of just IP addresses.)_

**Step 3: Sort the IPs together**


```Bash
cat access.log | awk '{print $1}' | sort
```

_(Result: All identical IPs are now grouped together.)_

**Step 4: Count the unique IPs**


```Bash
cat access.log | awk '{print $1}' | sort | uniq -c
```

_(Result: A list showing how many times each IP appears, e.g., "5 192.168.1.10", "1500 10.0.0.5".)_

**Step 5: Sort by the highest count (Numerical sorting)**


```Bash
cat access.log | awk '{print $1}' | sort | uniq -c | sort -nr
```


---
