# ctf-writeup
CTF report and writeup for my cybersecurity challenge 
# CTF Report: [Binary Instrumentation 3]

## Overview

**CTF Name:** [PicoCtf]  
**Challenge Name:** [Binary Intrusmentation 3]  
**Category:** [Reverse Engineering]  
**Difficulty:** [Hard]  

## Challenge Description

[The challenged provided a windows excutable and The executable was designed to write the flag but it seems like I messed up few things on the way? Can use find a way to get it to work?]

## Tools Used

- [unzip]
- [file]
- [strings]
- [objdump]
- [xz]
- [base64]

## Steps I Took

### Step 1
I used objdump to inspect the sections of the executable: objdump -h bin-ins.exe One section that stood out: .ATOM
This section was much larger than the others, which made it suspicious this is because Large unusual sections often contain packed or compressed data.

### Step 2

[The .ATOM section started at file offset 0x6000, so I extracted it: dd if=bin-ins.exe bs=1 skip=$((0x6000)) of=ATOM.bin Then I checked the file type: file ATOM.bin It identified the data as LZMA-compressed: LZMA compressed data]

### Step 3
Since the .ATOM section was LZMA-compressed, I decompressed it: xz --format=lzma -dc ATOM.bin > payload.bin Then I checked the new file: file payload.bin The output showed that payload.bin was another Windows executable: PE32+ executable for MS Windows, x86-64 This meant the original executable was acting like a wrapper or loader for a hidden executable.

### Step 4
I ran: strings payload.bin This revealed several important strings:

[+] Let me get started!
C:\random\output_flag.txt
cmd.exe /c echo testing if redirection works
[!] I didn't work!
cmd.exe /c echo
[+] I think I worked!

This showed that the program was trying to write output to: C:\random\output_flag.txt It also looked like it used cmd.exe /c echo to print something into the file.

### Step 5

### Step 6

## Flag

```text
flag{put_your_flag_here}
