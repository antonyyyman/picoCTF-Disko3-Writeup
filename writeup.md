# DISKO 3

Getting back into forensics, I thought I would start off with an easy CTF. This is DISKO 3 on picoCTF. Note this writeup will focus more on a Windows based solution.

## Link to CTF: 
https://play.picoctf.org/practice/challenge/507 

## Description
*Can you find the flag in this disk image? This time, its not as plain as you think it is!*

## Situation
We're given a compressed disk image and expect a flag to be somewhere within, but not clearly visible...

# Initial handling
While hash verification isn’t strictly necessary in a CTF context (no reference hash is provided), I include it here to demonstrate proper forensic workflow and evidence handling principles e.g., chain of custody. 

> As this step has no bearing on obtaining the flag, you can skip to [Step 1](#step-1) if you're not interested. For real world implications of why this is important skip to [Real World context](#real-world-context-optional) and come back (Or go there later after reading through)

After downloading the file I'll generate a hash using PowerShell. 

> Get-FileHash "C:\Users\anton\OneDrive\Documents\CTF\Pico\Disko 3\disko-3.dd\disko-3.dd" -Algorithm md5

![Get-FileHash Output](/writeup/images/Get-FileHash.png "Get-FileHash Output")

> Note: In real-world DFIR, this hash would be compared against the acquisition hash to verify integrity. While MD5 is outdated, it is sufficient for demonstration purposes.

# Step 1
I open up Autopsy, create a new case and set up my case. After setting up my workspace it's time to add the image by hitting the *"Add Data Source"* button on the top left.

I loaded the disk image into Autopsy using the default ingest configuration. Autopsy provides a fast overview of file system artifacts, including deleted files and archives, without requiring manual carving.

Once ingestion completed, I began reviewing available artifacts.

# Step 2
Now it's time to conduct some analysis.

With no obvious user files present, I checked Deleted Files early since CTFs often hide flags in non-active file system areas.
![Deleted Files in Autopsy](/writeup/images/autopsy-deleted-files.png)

So far nothing worth noting, we could extract these files and run analysis on them but let's look elsewhere for now.

Next, I reviewed Archives, which stood out due to the number of items present.
![Flag found in Deleted Files](/writeup/images/autopsy.png)

And here we have something worth noting **flag.gz**
> Note: .gz is a compressed archive file created by GNU Zip, commonly found in Linux systems 

I want to look into this further, let's right click it and extract it
![Extracting a file from Autopsy](/writeup/images/autopsy-extract-file.png)

After choosing a location to extract it to I now have a .gz file in that directory, let's extract it again with Windows.
![Extracting the file using windows](/writeup/images/windows-extract-again.png)

After extracting it I'll head into the directory and there should be a single file, I'll use the same process in step 1 to select the file and click *"Copy as Path"*

Now I'll go back to PowerShell and use the Get-Content command to retrieve the contents of the file.
> PS C:\Users\anton> Get-Content -Path "C:\Users\anton\OneDrive\Documents\CTF\Pico\Disko 3\flag\flag"

![Capturing the flag](/writeup/images/captured-the-flag.png)

And there we have it! The flag!
> picoCTF{n3v3r_z1p_2_h1d3_654235e0}

> Note: It also would have been possible to simply double click the file and attempt to open it with an application such as notepad. If the file were binary (e.g., an image), I’d identify it with file or view headers before opening it.


# Real world context (Optional)
Here I'll provide some context into some of the steps.
## Why verify hash
In real-world DFIR, hashing is fundamental to demonstrating evidence integrity. During acquisition, a hash of the original media is generated and compared against the forensic image to show the data has not changed during handling. While hashing alone does not guarantee admissibility, it is a critical component of chain-of-custody and evidence validation in both law enforcement and corporate investigations.

In this CTF, hashing is included for completeness rather than necessity, as no reference hash is provided. For more on hashes see [Hashing](#hashing)

## Why deleted files
In many investigations, relevant artifacts are not present in active user directories. Deleted files, unallocated space, and archived data are common locations for intentionally hidden or removed information. Given the challenge hint that the flag was “not as plain as you think,” reviewing deleted artifacts was a reasonable early step, even though it did not ultimately yield the flag in this case.

# Conclusion
DISKO 3 was a straightforward challenge but a good refresher on basic forensic workflows. While not particularly difficult, it reinforced the value of systematically reviewing non-obvious file system artifacts such as archives.

# Supplementary material
## Hashing
https://www.crowdstrike.com/en-au/cybersecurity-101/data-protection/data-hashing/ 

https://www.forensicsware.com/blog/hash-values-and-hashing/
