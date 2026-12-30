
# Digital Footprint - TryHackMe

## Room Information
- Platform: TryHackMe
- Category: OSINT
- Difficulty: Beginner
- Room: [Digital Footprint](https://tryhackme.com/room/digitalfootprint)
- Status: Completed

## Overview
TryHackMe – Digital Footprint is a beginner-friendly OSINT challenge built around a fictional company called ACME Jet Solutions.

## Learning Objectives
- Image analysis
- Geolocation
- Historical website research
- Document analysis

## Task 1: The Leaked Photo

### Objective
A leaked photo from the company, and my first task is to find the location where the image was taken.

### Investigation
For this, I first downloaded the image. Then I used the **exiftool** tool to check its metadata.

### Findings
After scanning the image with **exiftool**, I found GPS longitude and latitude coordinates that could be used to identify the location.

### Conclusion
To get my answer, I searched for the location using the GPS coordinates. I also had to pay attention to the direction of the coordinates when checking the location.

With that, I was able to identify the city where the photo was taken.

**Answer:** `THM{}`

## Task 2: Archived Company Website

### Objective
The company had been going around claiming to have been founded in 2025, but one of its former employees, who was overworked and underpaid, decided to get back at the company and reveal that it had existed long before then.

But of course, we can't just believe the word of an enraged employee, so we'll do some digging through the web archive.

### Investigation
Of course, since it was a website, my first thought was to use the **ping** command on the domain, but both ping and curl failed.

After being at a loss about what to do, I did some research and found out about the **Wayback Machine**, which stores archived versions of websites.

I searched for the company's domain and found archived records of the website.

### Findings
The archived records showed that the website had existed long before the company claimed it was founded.

### Conclusion
The Wayback Machine helped me verify the company's history instead of relying only on what the former employee claimed.

You can check the archived records here:
https://archive.org/search?query=warc-acme.com

**Answer:** `THM{}`

## Task 3: Mysterious Landmark

### Objective
The task was to identify a landmark shown in an image.

### Investigation
I started by examining the image and looking for recognizable structures.

Using an image search, I was able to identify the tall structure in the picture as the **Spire of Dublin**.

After identifying the Spire, I needed to find the building beside it. I directly prompt "what's the name of the building to the right of the iconic landmark Spire that played a big role in that specific country independence" to an AI model.

I directly got my answer.

### Findings
The building I was looking for was the **General Post Office** in Dublin.

### Conclusion
This task showed how identifying one recognizable landmark can help narrow down the location of another building nearby.

**Answer:** `THM{}`

## Task 4: Internal Documents

### Objective
The final task involved investigating an internal document to find information that could lead to the final flag.

### Investigation
I was given an ODT document to investigate.

After checking the document, I noticed information about a video the company was planning to release.

I then checked the document's metadata using **exiftool** and found a username:

`markwilliams7243`

I used this username as a search clue and tried looking for an account associated with it. After the first try a Youtube account poped up at the top.

### Findings
I was able to find the account connected to the username and locate the information needed to complete the task.

### Conclusion
The document's metadata turned out to be important. Even though the document itself contained information about a video, its metadata provided a username that helped me continue the investigation.

**Answer:** `THM{}`

## Lessons Learned

- Images can contain metadata that reveals useful information, including GPS coordinates.
- The Wayback Machine can help investigate a website's history.
- Image searches and map services can be used together to identify unfamiliar locations.
- Document metadata can reveal information that isn't immediately visible when opening a file.
- OSINT involves collecting and connecting small pieces of information to reach a conclusion.

## References
- [TryHackMe - Digital Footprint](https://tryhackme.com/room/digitalfootprint)
- [ExifTool](https://exiftool.org/)
- [Internet Archive - Wayback Machine](https://web.archive.org/)
- [Google Maps](https://maps.google.com/)
