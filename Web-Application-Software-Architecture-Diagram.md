A work-in-progress diagram of the web application software architecture diagram for the CLTK frontend (Meteor/Node.js) and API (Flask/Python) applications:

![](https://github.com/cltk/cltk_frontend/wiki/images/CLTK Web Applications Architecture.png)
[Original Link](https://creately.com/diagram/ilx7cvxj1/RTsbzuZFryiNteuy8LQTzLxEqdM%3D)

The general idea is that the Meteor application will sync content to its database from the flat JSON files served by the CLTK API application as Text objects (see Texts collection schema in the cltk_frontend application files). After the source text has synced, for each Text object, the Meteor application will query the API application for related content such as Definitions, Commentary, Translation, Related Passages, Entities, Scansion, etc.  It will cache these results in its database as well (creating new collections for related content as necessary). 

For any CPU-/resource-intensive heavy-lifting that the API application has to do, it should offload these tasks as AWS Lambda functions (only when scaling this application is necessary). 