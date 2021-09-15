### Contents
* [Core Concepts](Tree)
* [[Tree Creation]]
* [[Infrastructure As Code]]
* **Migration**
    * [Step 1: Export Your Tree](#step-1-export-your-tree)
    * [Step 2: Parameter Transformers](#step-2-parameter-transformers)
    * [Step 3: Construct A Tree Plan](#step-3-construct-a-tree-plan)
    * [Step 4: Apply Your Tree](#step-4-apply-your-tree)
* [[Tree Manipulation]]
* [[Extensibility]]

Using PrtgAPI's [infrastructure as code](Infrastructure-As-Code) model, PRTG nodes can easily be instantiated and configured across a variety of PRTG servers. This is all very well and good if you've configured configured your entire PRTG system via infrastructure as code from scratch, but what if you have an existing system with tens of thousands of existing sensors and devices?

In this article, we will explore how PrtgAPI can be used to export your entire PRTG object tree to a PowerShell config file, and then apply that tree to a completely different PRTG server.

At a high level, there are x steps must be required in order to migrate your PRTG objects between two servers

1. Export your tree
2. Develop any required parameter transformers
3. Construct a plan for applying your tree on the target server
4. Apply the tree. Fingers crossed!

## Step 1: Export Your Tree

## Step 2: Parameter Transformers

## Step 3: Construct A Tree Plan

## Step 4: Apply Your Tree