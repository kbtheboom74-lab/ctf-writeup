# CTF Report: [PowerAnalysis: Part 2]

## Overview

**CTF Name:** [PicoCTF]  
**Challenge Name:** [PowerAnalysis: Part 2]  
**Category:** [Cryptography]  
**Difficulty:** [Hard]  

## Challenge Description

[This embedded system allows you to measure the power consumption of the CPU while it is running an AES encryption algorithm. However, this time you have access to only a very limited number of measurements. The challenge provided a zip file containing power-consumption traces for a sample of encryptions.]

## Tools Used

- [unzip]
- [python3]
- [numpy]
- [csv]

## Steps I Took

### Step 1
I downloaded and extracted the traces.zip file: unzip traces.zip This gave me a directory called traces/ containing CSV files. Each CSV file had the plaintext used for one AES encryption on the first row, followed by rows of power consumption measurements taken during the encryption.

### Step 2

[I examined the structure of the CSV files. Each file had a header row with the plaintext in hex, then each following row had a timestamp and a power measurement value. The limited number of traces meant I needed an efficient attack, so I chose Correlation Power Analysis (CPA) which works well even with fewer traces.]

### Step 3
I wrote a CPA attack script in Python. The attack works by exploiting the relationship between the data being processed and the power consumed. For AES, the first operation is the SubBytes step, where each plaintext byte is XORed with a key byte and then passed through the S-Box lookup table. The Hamming weight (number of 1 bits) of the S-Box output correlates with the power consumption.

### Step 4
For each of the 16 key bytes, I tried all 256 possible key guesses (0x00 to 0xFF). For each guess, I computed the hypothetical Hamming weight of SBOX[plaintext_byte XOR key_guess] for every trace. Then I calculated the Pearson correlation coefficient between these hypothetical Hamming weights and the actual power measurements at each time sample.

### Step 5
The key guess that produced the highest correlation with the actual power traces was selected as the correct key byte. I repeated this for all 16 bytes of the AES key. The script printed the recovered key byte by byte along with the correlation strength for each.

### Step 6
After running the attack against all traces, the script recovered the full 16-byte AES encryption key in hexadecimal.

## Flag
picoCTF{<recovered_key_hex>}

#What I learned
From this challenge I learned about side-channel attacks, specifically Correlation Power Analysis (CPA). I learned that even when you cannot break the math behind AES, you can recover the secret key by analyzing the physical power consumption of the device running the encryption. The Hamming weight model lets you predict how much power each operation should use, and by correlating those predictions with real measurements, you can figure out the key one byte at a time.
