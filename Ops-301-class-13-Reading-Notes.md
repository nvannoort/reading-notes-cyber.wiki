# Ops 301 class 13 Reading Notes

## What exactly is “Active Directory” and are the key services it provides?

* Active Directory Domain Services (AD DS) – the core Active Directory service used to manage users and resources.
* Active Directory Lightweight Directory Services (AD LDS) – a low-overhead version of AD DS for directory-enabled applications.
* Active Directory Certificate Services ([AD CS](https://searchwindowsserver.techtarget.com/definition/Active-Directory-Certificate-Services-AD-CS)) – for issuing and managing digital security certificates.
* Active Directory Federation Services ([AD FS](https://searchmobilecomputing.techtarget.com/definition/Active-Directory-Federation-Services-AD-Federation-Services)) – for sharing identity and access management information across organizations and enterprises.
* Active Directory Rights Management Services ([AD RMS](https://searchwindowsserver.techtarget.com/definition/Microsoft-Active-Directory-Rights-Management-Services-AD-Rights-Management-Services)) – for information rights management (controlling access permissions to documents, workbooks, presentations, etc.)

## What are the differences between a domain, forest, and tree in Active Directory?

* A domain is a collection of objects (e.g. users, devices) that share the same Active Directory database. A domain is identified by a DNS name like company.com.
* A tree is a collection of one or more domains with a contiguous namespace (they have a common DNS root name like marketing.company.com, engineering.company.com, and sales.company.com).
* A forest is a collection of one or more trees that share a common schema, global catalog, and directory configuration—but aren’t part of a contiguous namespace. The forest typically serves as the security boundary for an enterprise network.

## How can objects (e.g. users, devices) within a domain be grouped?

Organizational Units (OUs): These are the primary way of grouping objects for administrative purposes. They are containers within a domain in which you can place users, groups, computers, and other OUs. This allows for a flexible, hierarchical organization that reflects your organization's structure and needs. You can apply Group Policies to these OUs to manage the settings for all objects within the OU.

Groups: Groups in AD are used to collect user accounts, computer accounts, and other groups into manageable units. There are different types of groups within Active Directory such as Security Groups and Distribution Groups. Security Groups are used to collect user or computer objects for applying security permissions across AD. Distribution Groups are typically used with email applications for sending mail to large groups of users. There are also several scopes for groups including Domain Local, Global, and Universal, each with its own rules and purposes.

Containers: These are similar to OUs, but they cannot have Group Policy Objects (GPOs) directly applied to them. They're mainly used to hold system-related objects.

## Explain the benefits of Active Directory, as you would to a family member.

Active Directory is like the phonebook of a big company's computer network. It keeps track of all the employees (user accounts), their desks or offices (computers), and even the keys to the supply closet (access permissions).