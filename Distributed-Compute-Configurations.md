# Background

HEC-WAT computations with the Flood Risk Analysis computation option created a design problem for the development team. While our computes were theoretically sound and the computes were possible, the compute times were untenable. Many of the products used in HEC-WAT required a single instance of the application active at any time, which lead our team towards a distributed compute that leverages many virtual machines independently computing a portion of the total compute.

# The Controller Node and the Compute Nodes
The Distributed Compute is broken into two major pieces, the controller node and the compute nodes. 

The Controller node and Compute nodes can be downloaded here:
https://github.com/HydrologicEngineeringCenter/WAT_Configs/tree/DC_Master (Controller)
https://github.com/HydrologicEngineeringCenter/WAT_Configs/tree/DC_ComputeNode (Compute Node)

## Controller Node
There is one controller node per WAT simulation. This node communicates with the distributed compute grid and facilitates assigning jobs to each compute node, presenting progress to the user, and organizing results received from the compute nodes. The user manages the controller node through the HEC-WAT interface.

Place the default-config.xml in C:\Programs\DC

[Common Issues](https://github.com/HydrologicEngineeringCenter/WAT_Configs/wiki/Common-Controller-Node-Issues)

## Compute Node
There can be many compute nodes per WAT simulation. These nodes receive jobs from the distributed compute grid, compute them, and send results back to the controller node. The compute node is initialized via a batch file (computenode.bat). This launches a compute node that becomes part of the distributed compute grid. When the controller node sends a message to compute a WAT simulation job, the compute node starts an instance of HEC-WAT, checks to see if all of the necessary files are present in the proper locations for the project, computes the job, and reports results or failure of the compute.

Place the default-config.xml in C:\Programs\DC

[Common Issues](https://github.com/HydrologicEngineeringCenter/WAT_Configs/wiki/Common-Compute-Node-Issues)

# Splitting up Jobs with a distributed compute

There are two main options for splitting up a job in a distributed compute:
1. Split by Realization
2. Split by Lifecycle

These options allow for customization of how long of a job is sent to any given compute node. In general we advise to split the jobs by lifecycle so that more compute nodes can be leveraged. 

# 