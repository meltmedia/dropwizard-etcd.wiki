# Clustering Processes

The cluster bundle provides an assignment service, for managing process lifecycle among members of a cluster.  Currently, this feature handles process assignment, very basic balancing, and process lifecycle.

## Definition

Processes are defined by placing JSON documents in a predetermined directory in etcd.  These documents are then watched on each node and modified to track assignments in the cluster.

## Assignment

Nodes each manage their own assignments based on the assignedTo property contained on the process definitions.  Periodically, the assignment service looks at the watched state of the jobs and cluster members to determine if it needs to adjust its assigned set of nodes.  If a change is required, it then attempts to assign or unassign one process in etcd.  After the assignment change is reflected in the model, another decision is made (current bug).

## Lifecycle

For each process definition assigned to the current node, a process implementation is created and its start method is called.  When the processes definition is changed or deleted, the process' stop method is called and a new process is created if needed.