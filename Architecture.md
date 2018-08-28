
# Component design

Note: Transparent components haven't been implemented yet.

The Hobnob is being developed leveraging the Ports & Adapters architecture (aka Onion architectue). The following bounded contexts have been identified so far:
* Posting - submitting the articles/posts and comments
* Search - indexing and searching the content
* Rating - tracking the rates of particular items
* Identity and access management
* Security

![The diagram](https://lh3.googleusercontent.com/aTAjtJND6z6QWtOPyLzF2abOhZF4rOv_wcnVVx3oQbICFKtKW3lkLneWUutAujuN9NRQl8S4XSN4Uw=w2880-h1446)