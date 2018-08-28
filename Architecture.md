
# Component design

Note: Transparent components haven't been implemented yet.

The Hobnob is being developed leveraging the Ports & Adapters architecture (aka Onion architectue). The following bounded contexts have been identified so far:
* Posting - submitting the articles/posts and comments
* Search - indexing and searching the content
* Rating - tracking the rates of particular items
* Identity and access management
* Security

![diagram](https://lh3.googleusercontent.com/BfOtxL84sOvWzip2G6TWG3G6lHTJLEBdVZBBOyj8xf1lApyjrk20wjs8Ro_m3VEKvKc2-DxONpjLwgVYtpKa=w2742-h1400)