# Day 2: Linux Links and Text Commands

Practised on an AWS EC2 Ubuntu instance.

## 1. Soft Link (Symbolic Link)

A soft link is a shortcut that points to a file's **path**.

```bash
ln -s /home/ubuntu/devops/devops-file.txt softlink-file
ls -l          # softlink-file -> /home/ubuntu/devops/devops-file.txt
cat softlink-file
```

- A change to the original file shows through the link.
- If the original is deleted or moved, the link breaks.
- `cat softlink-file` failed inside `~/devops` because the link is in `~`, not in `~/devops`.

## 2. Hard Link

A hard link is another name for the **same data** (same inode).

```bash
ln /home/ubuntu/linux-pratice/career.txt harlink-file
rm /home/ubuntu/linux-pratice/career.txt
cat harlink-file   # the data is still available
```

- Normally cannot link a directory or cross filesystems.
- Watch for extra spaces: `ln /home/ubuntu/ linux-pratices/career.txt name` is read as three arguments and fails.

| Feature | Soft link | Hard link |
|---|---|---|
| Command | `ln -s` | `ln` |
| Points to | Path | Data (inode) |
| Original deleted | Link breaks | Data remains |
| Directories | Allowed | Not allowed |

## 3. Text Commands

| Command | Purpose |
|---|---|
| `cut -b 1 myfile.txt` | Print the 1st byte of each line |
| `cut -b 7-10 myfile.txt` | Print bytes 7 to 10 |
| `echo "hello bhai" \| tee hello.txt` | Show output and save it to a file |
| `sort hello.txt` | Sort lines |
| `diff demofile.txt hello.txt` | Compare two files |
| `wc hello.txt` | Count lines, words and bytes |

- In `diff` output, `1c1` means line 1 must change. `<` is the first file, `>` is the second.
- `wc` without a file name waits for keyboard input. Press `Ctrl+D` to finish or `Ctrl+C` to cancel.

## Practice Tasks

Do these in a new folder:

```bash
mkdir ~/practice2 && cd ~/practice2
```

1. Create `server.txt` containing `web server running`.
2. Create a soft link `soft-server` and a hard link `hard-server` to it.
3. Run `ls -li`. Which two entries share an inode number?
4. Add a line with `echo "port 80 open" >> server.txt`. Read it through both links.
5. Delete `server.txt`. Run `cat` on both links and note the difference.
6. Recreate `server.txt` with new text. Which link shows the new text?
7. Using `echo` and `tee`, save `LINUX SUPPORT` to `role.txt`.
8. Using `cut`, print only `LINUX`, then only `SUPPORT`.
9. Create `fruits.txt` with `mango`, `apple`, `banana` on separate lines. Sort it and save the result to `sorted.txt`.
10. Compare `fruits.txt` with `sorted.txt` using `diff`.
11. Count the lines in `fruits.txt` using `wc -l`.

<details>
<summary>Answers (try first)</summary>

```bash
echo "web server running" > server.txt                 # 1
ln -s server.txt soft-server; ln server.txt hard-server # 2
ls -li                                                  # 3: server.txt and hard-server
echo "port 80 open" >> server.txt                       # 4
cat soft-server hard-server
rm server.txt                                           # 5: soft fails, hard works
cat soft-server; cat hard-server
echo "new text" > server.txt                            # 6: soft-server
cat soft-server
echo "LINUX SUPPORT" | tee role.txt                     # 7
cut -b 1-5 role.txt; cut -b 7-13 role.txt               # 8
printf "mango\napple\nbanana\n" > fruits.txt            # 9
sort fruits.txt | tee sorted.txt
diff fruits.txt sorted.txt                              # 10
wc -l fruits.txt                                        # 11: 3
```

</details>

## My Completed Practice (29 Dec 2026)

### Links with `server.txt`

```bash
echo "Web Server Running" > server.txt
ln -s /home/ubuntu/server.txt soft-server
ln /home/ubuntu/server.txt hard-server
ls -li                        # server.txt and hard-server share inode 290600
echo "port 80 open" >> server.txt
echo "this port 22" >> server.txt   # visible through both links
rm server.txt
cat hard-server               # old data is still there
echo "This new server file" > server.txt
cat soft-server               # This new server file
cat hard-server               # still the old three lines
```

**Learned:** a soft link follows the path, while a hard link stays with the original data.

### `tee` and `cut`

```bash
echo "LINUX SUPPORT" | tee role.txt
cut -b 1-5 role.txt           # LINUX
cut -b 7-13 role.txt          # SUPPORT
```

### `sort`, `diff` and `wc`

```bash
echo "banana" > fruits.txt
echo "mango" >> fruits.txt
echo "apple" >> fruits.txt
sort fruits.txt > sorted.txt
diff fruits.txt sorted.txt
wc -l fruits.txt              # 3
```

`diff` output:

```text
0a1
> apple
3d3
< apple
```

This means: add `apple` at the top and delete it from line 3.

**Mistakes I fixed**
- `>` overwrites a file, so use `>>` to add lines.
- `cp` only copies a file. Use `sort file > newfile` to save sorted output.
