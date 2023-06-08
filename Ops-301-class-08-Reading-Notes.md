# Ops 301 class 08 Reading Notes

## Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.

* Authentication is like the security check at the entrance. The security guard checks your ID to confirm that you are indeed the person you say you are. This is done through various means in computer networks, like using usernames and passwords, biometrics, etc.

* Once you are inside, Authorization comes into play. This is akin to what areas of the event you can access. For example, all guests might be allowed into the main hall, but only VIP guests are allowed into the VIP lounge. Similarly, in computer networks, this determines which resources a user can access and what they can do with them, based on their permissions.

* Lastly, Accounting is like a log kept by the security staff about when you entered the event, when you left, which areas you visited, etc. In computer networks, it records what the user did, when they logged in, how long they were logged in, what resources they accessed, and so on. This is useful for auditing, billing, and trend analysis.

## What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?

If the ACS (Access Control Server) fails to authenticate a user during AAA (Authentication, Authorization, and Accounting) implementation, there are several steps an administrator might take to diagnose and resolve the problem:

1. Check User Credentials: Verify whether the user is entering the correct username and password. Misentered information is a common issue.

1. Examine ACS Configuration: Check the ACS server to see if it's configured correctly. Confirm that the user account exists, that the password is correct, and that the account is enabled and has the correct permissions.

1. Check Network Connectivity: Confirm the ACS server is reachable and there is network connectivity between the ACS server and the client or NAS (Network Access Server).

1. Review Server Logs: Inspect the logs of the ACS server. They can often provide insight into why an authentication attempt failed.

1. Test with Other User Accounts: Try to authenticate with a different user account. If other accounts can be authenticated, the problem likely lies with the specific user's account.

1. Ensure Software is Up-to-date: Make sure that the software on the ACS server is up-to-date. Sometimes, software bugs can interfere with the authentication process.

1. Restart the ACS Server: As a last resort, try restarting the ACS server. Sometimes, a simple restart can fix temporary issues.