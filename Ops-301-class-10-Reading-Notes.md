# Ops 301 class 10 Reading Notes

## How can one host within a VPC any services that need to be public? 
A VPC (Virtual Private Cloud) in AWS allows you to host services needing public access. Set up a public subnet, attach an Internet Gateway, configure Route Tables for traffic flow, and apply Security Groups for instance-level control.

## What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?

Publicly accessible services include web servers, application servers, public load balancers, and CDNs. Privately accessible services might be databases, data processing apps, internal APIs, and backend servers.

## What are the trade-offs of using a VPC vs traditional infrastructure?

VPC vs. traditional infrastructure trade-offs involve scalability (VPCs are more scalable), security (VPCs can offer enhanced security but need careful setup), cost (VPCs have complex, usage-based pricing), control (traditional infrastructure offers more), maintenance (less hands-on with VPCs), speed of deployment (VPCs are generally quicker), and availability (VPCs can offer greater availability due to AWS's geographically separate zones).