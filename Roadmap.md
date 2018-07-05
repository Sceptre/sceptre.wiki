# Sceptre Roadmap 

This Wiki outlines the immediate Roadmap for Sceptre. 

# Version 1.3.5

Priority: Fix the current remaining bugs in Version 1. No new features. 


## Not Started 

- [ ] [Explicit Dependencies Not Honoured](https://github.com/cloudreach/sceptre/issues/298)

- [ ] [Cannot launch-env With Config as Top Level](https://github.com/cloudreach/sceptre/issues/159)

- [ ] [Wait for Stacks to be Created When Resolving](https://github.com/cloudreach/sceptre/issues/38)


## In Progress 

- [ ] [Detect Cycles Failing with Sibling
  Sub-Environments](https://github.com/cloudreach/sceptre/issues/302)

- [ ] [Confusing ChangeSet Error Message](https://github.com/cloudreach/sceptre/issues/160)

- [ ] [Dependencies Prefix Requirements](https://github.com/cloudreach/sceptre/issues/187)

- [ ] [Better Error Messages Non-Leaf Environments](https://github.com/cloudreach/sceptre/issues/249)

## Complete

- [x] [Non-existent stack reference in stack_output](https://github.com/cloudreach/sceptre/issues/148)

- [x] [Throttle Integration Tests API Requests](https://github.com/cloudreach/sceptre/issues/271)

- [x] [Improve visibility of integration test results](https://github.com/cloudreach/sceptre/issues/382)


# Version 2.0.0 

Priority: Make the required breaking changes to CLI and API to make Sceptre more usable and
extensible. 


## Done 

- [x] Improved CLI

    - [#60](https://github.com/cloudreach/sceptre/issues/60)
	- [#241](https://github.com/cloudreach/sceptre/issues/241)
	- [#76](https://github.com/cloudreach/sceptre/issues/76)


- [x] Improved Python API
	- [#62](https://github.com/cloudreach/sceptre/issues/62)


- [x] Intestate Stack objects directly
	- [#5](https://github.com/cloudreach/sceptre/issues/5)


- [x] ConfigReader Class
	- [#259](https://github.com/cloudreach/sceptre/issues/259)


- [x] Reusable Hooks and Resolvers
	- [#246](https://github.com/cloudreach/sceptre/issues/246)


- [x] Improved Cross Region/Account Support
	- [#257](https://github.com/cloudreach/sceptre/issues/257)


## Under Development

- [ ] Rename Environments
	- [#253](https://github.com/cloudreach/sceptre/issues/253)


## Not Started 
- [ ] Documentation
	- [#306](https://github.com/cloudreach/sceptre/issues/306)


- [ ] Refactor Stack Dependency Handling
        - [#422](https://github.com/cloudreach/sceptre/issues/422)


# Version 2.1.0 

Priority: Better CloudFormation support
	
  - [ ] Output Exports
    - [#93](https://github.com/cloudreach/sceptre/issues/93)


  - [ ] AWS::Include
	- [#94](https://github.com/cloudreach/sceptre/issues/94)


  - [ ] Nested Stacks
    - [#95](https://github.com/cloudreach/sceptre/issues/95)


  - [ ] StackSets
    - [#177](https://github.com/cloudreach/sceptre/issues/177)


  - [ ] SAM
	- [#324](https://github.com/cloudreach/sceptre/issues/324)


  - [ ] Detection Drift
    - [#275](https://github.com/cloudreach/sceptre/issues/275)


# Version 2.2.0 

Priority: Add features to assist with configuration and templates. 

- [ ] External Templates
    - [#213](https://github.com/cloudreach/sceptre/issues/213)


- [ ] More "Stack-Group" Level Commands
    - [#65](https://github.com/cloudreach/sceptre/issues/65)


- [ ] Non-scalar Resolver/Hook Arguments
    - [#140](https://github.com/cloudreach/sceptre/issues/140)


- [ ] Project Config with Sceptre.yaml
    - [#152](https://github.com/cloudreach/sceptre/issues/152)


- [ ] Terminal Protection Command
    - [#228](https://github.com/cloudreach/sceptre/issues/228)


- [ ] Improved Logo and Branding
    - TBC 


- [ ] Example Projects Repository
    - [#306](https://github.com/cloudreach/sceptre/issues/306)

- [ ] Better Sharing of Config Between Stacks
    - [#64](https://github.com/cloudreach/sceptre/issues/64)
