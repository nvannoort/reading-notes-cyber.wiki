# Ops 401 class 07 Reading Notes

## From your day to day computer use, provide examples of when data is at rest and when it is in transit.
### Data at rest
* Files stored on my hard drive
* Photos stored on my photo after they are taken
### Data in transit
* Streaming video
* Sending a text
* browsing the web

## Explain the role data encryption with regards to the CIA triad.

Confidentiality: This involves limiting access to information to authorized users only. Encryption plays a key role here by converting the readable data into an unreadable format. Only those who possess the encryption key can decrypt and access the original data.

Integrity: This ensures that the data is accurate and unchanged from its original format. It prevents unauthorized users from modifying data. While encryption alone doesn't guarantee integrity, it can be used in conjunction with techniques like hashing and digital signatures to ensure that data has not been tampered with during storage or transit. 

Availability: This ensures that data is accessible to authorized users when it is needed. Encryption can play a role in this aspect by protecting systems from attacks like ransomware, which can make data unavailable. Strong encryption practices make it harder for malicious actors to succeed with such attacks.