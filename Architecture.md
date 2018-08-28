
# Component design

Note: Transparent components haven't been implemented yet.

The Hobnob is being developed leveraging the Ports & Adapters architecture (aka Onion architectue). The following bounded contexts have been identified so far:
* Posting - submitting the articles/posts and comments
* Search - indexing and searching the content
* Rating - tracking the rates of particular items
* Identity and access management
* Security

![diagram](https://lh5.googleusercontent.com/2WY1kR92yXFbM4agHJRXrkVLQZkMapxD73VTHqSF3FluhdeZmwMvATM5v0lSfaYtkY-ykoY2EIiRtVR1sCie=w2742-h1400)