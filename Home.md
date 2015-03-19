# Overview

This program backs up a project from an issue repository.

Once if you have a read access to the project, this program retrieves the project data from the repository as much as possible. The backup copies are saved on the local file system. 

This program runs on the node.js environment.
 
## Issue repository

The version, v.0.1.0, supports only Jira. And it's tested against some specific Jira versions (5.x.x, 6.x,x).

# Architecture

* A _(issue) repository_ hosts multiple projects.
* A _project_ data is represented in a set or resources.
* A _resource_ can be retrieved via REST APIs of the repository.
* A backup process is described in a scenario.
* A _scenario_ is a hierarchy of scenes.
* A _scene_ describes how to get a type of resource from a repository.

## Scenario

A scenario is a directed graph (digraph) of its scenes. A successor scene depends on its predecessor scenes.

To back up is to play the scenario. To play it is to traverse its scene graph. On each scene in the course of traversal, the program collects the resources associated with the scene from the repository.

Different types of repositories (Jira, Trac, Redmine, Bitbucket, github, ...) have their own scenarios.


