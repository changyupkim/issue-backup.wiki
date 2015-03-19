# Overview

This program backs up a project from an issue repository.

Once if you have a read access to the project, this program retrieves the project data from the repository as much as possible. The backup copies are saved on the local file system. 

This program runs on the node.js environment.
 
## Supported repositories

As of v.0.1.0, the program only supports Jira.

### Jira

As of v.0.1.0, the program is tested against the following Jira versions.

* 5.x.x
* 6.x,x

# Architecture

* A _(issue) repository_ hosts multiple projects.
* A _project_ data is represented in a set or resources.
* A _resource_ can be retrieved via REST APIs of the repository.
* A backup process is described in a scenario.
* A _scenario_ is a hierarchy of scenes.
* A _scene_ describes how to get a type of resource from a repository.

## Scenario

A scenario is a directed graph (digraph) of its scenes. A successor scene depends on its predecessor scenes.

To back up is to play the scenario. To play it is to traverse its scene graph. On each scene in the course of traversal, the program collects the resources associated with the scene from the repository. A successor scene needs information that is collected at its predecessor scenes.

Different types of repositories (Jira, Trac, Redmine, Bitbucket, github, ...) have their own scenarios.

## Scene

A scene tells the program what resources are associated and how they can be collected.

# Designs

## Scene

The scene description includes the following items.

* id : identifier of the scene
* press : dependencies (predecessor scenes) that should be run beforehand 
* paths : parts of URLs. Paths to the resources in the repository. A dependent scene might need information from its predecessor scenes to construct this item.
* method : HTTP(S) verb to call the REST API
* resources : a converter which takes the response of the REST API call and transform it for persistence

## Persistence

A visit to each scene results in a file on a local file system. The file will be named after the ID of the scene.

The collected resources will be stored as an array. And a resource is represented as

    {
        id : (String, URL of the resource),
        contents : (Object, data of the resource)
    }