# Ops 401 class 06 Reading Notes

##  You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
Confidentiality- This principle concerns the protection of sensitive data. User want to know their data is safe and not being shared with unauthorized people. To insure this I would use the following
* Access Controls
* Encryption
* Secure Protocols

Integrity - This principle is about maintaining and assuring the accuracy and consistency of data over its entire life cycle. For this I would use the following
* Hashing Algorithms
* Version Control
* Data Validation

Availability - This principle ensures that the information is accessible to authorized users when they need it. I would use the following
* Redundancy and Backups
* Load Balancing
* Disaster Recovery Planning

##  Explain how hashing verifies data integrity using non-technical terms.
Hashing works by taking your work(file) and feeds it though a filter that will output the same result every time. Think of this as when you take a picture of you and run it through a filter on tic tok that gives you the same changed photo every time. looking at the result you might not know what the original pic looked like but you can confirm whether the photo you have is the same as the original

##  How is hashing and encryption different?

The main difference between hashing and encryption is reversibility. Encrypted data can be turned back into its original form if you have the key, while hashed data cannot be turned back into the original data - it's a one-way process. This makes hashing useful for verifying data integrity (as the data can't be recovered from the hash), while encryption is useful for keeping data confidential (as the data can be recovered if you have the key).