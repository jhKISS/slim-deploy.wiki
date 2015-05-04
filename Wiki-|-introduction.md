# Welcome to the slim-deploy wiki!

## The idea behind
Some developers (like me) are leazy. And I'm a developer with an affection to system integration. I prefer a "fresh" maschine whenever I'm starting with a new project. 

**The question:**

What's a 
-safe, 
-flexible 
and 
-easy 
way to do so? 

**The answer (hopfully):**

This repro - at least finaly.

## Some important points of the design
It's clearly fixed which are the points of interest. What are the included and excluded key stones?
- The new maschine will be driven by an VMware Player.
- The virtual hardware: 2 Processors with 4 GB RAM - everybody should feel free to make better (bigger) hardware defintions.
- The deployment frontend: PHP
- The PHP Framework for developing: Symfony - dependency injections and the focus on reusability fit to slim deploy
- Creating the virtual machine: just a script
- The OS: The current Ubuntu Desktop LTE(!)
- How to install: The chroot way
- A dependency focused orchestration of the different package solutions will be a point of interest.
- DNSCurve can be used to do the source authentification. This is necessary - thanks to Prism & Co.
- No permanent links to external sources: slim-deploy has the developers virtual machine in mind, not the creation of an additional lighthouse as privacy nightmare.
- Countless bundles to plug in into slim-deploy are imaginable, for example a fonts-bundle and/or repro or a licence-manager with respect to the contributors licences.
- configuration plugins
- There should be no need to count the produced code as erased. An integrated backup-framework has not to be an add. It's part of the core solution - a customizable part of the core certainly.

## Limitations
- Some parts of the project are so complex - there will be a need to outsource them into a/some project(s) seperately.
- No reinvention of a wheel: Thanks to git!

## Licence
Code: Apache 2.0

Content: BY