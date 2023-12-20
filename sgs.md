Multiple teams and projects are already using this test Kubernetes cluster. To isolate the resources and prevent any naming conflicts, create a new namespace named team-12-employees using kubectl .

Store the configuration required to create the namespace in a Kubernetes manifest file named k8s-namespace.yaml using the YAML format. Delete the namespace and re-create the namespace from the manifest file.

Finally, set the new workspace as the preferred workspace.

Make sure to use the imperative approach for managing Kubernetes objects.



1. Use the following command to create a new namespace named team-12-employees:

kubectl create namespace team-12-employees

A confirmation message should appear right after entering the command.