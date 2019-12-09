## Course Content

Diagrams:

https://github.com/StephenGrider/DockerCasts/tree/master/diagrams

Main repository (includes Skaffold section):

https://github.com/StephenGrider/DockerCasts

Completed code for the AWS React single container project:

https://github.com/StephenGrider/docker-react

Completed code for the AWS Multi Docker Project:

https://github.com/StephenGrider/multi-docker

Completed code for the Multi K8s Project:

https://github.com/StephenGrider/multi-k8s

***

### Minikube

Start by executing installation:

`$ minikube start`

To check the status on running minikube:

`$ minikube status`

`$ kubectl cluster-info `

Now Minikube is started, a Kubernetes context called "minikube" is set by default during startup. You can switch between contexts using the command:

`$ kubectl config use-context minikube`

### Feed a config file to Kubernetes

`$ kubectl apply -f <filename>`

Alternatively, use the name of the folder to deploy numerous config files at the same time:

`$ kubectl apply -f <directory>`

### Print the status of all running pods

Once Kubernetes has completed downloading the containers, you can see the containers running by using the command:

`$ kubectl get pods`

and

`$ kubectl describe pods`

For more detailed information (such as the IP address internal to the VM), use the command:

`$ kubectl get pods -o wide`

To get the running services, use the command:

`$ kubectl get services`

### Get the IP of the VM

Don't use localhost when running minikube, need to use the ip of the virtual machine. To get this use the following command:

`$ minikube ip`

### Trigger deployment updates

After making changes to the multi-client container, build the new image tagged with a version number (v2):

`$ docker build -t bradsorour/multi-client:v2 .`

Push the image to Docker (from inside the client directory):

`$ docker push bradsorour/multi-client:v2`

Trigger deployment updates:

_Use an imperative command to update the image version the deployment should use._

`$ kubectl set image deployment/client-deployment client=bradsorour/multi-client:v2`

### Docker server in the virtual machine

To configure docker client to access docker server running in the virtual machine (Kubernetes Node), use the following command:

`$ eval $(minikube docker-env)`

This is a temporary setting and only configures your current terminal window.

Running the `$ docker ps` command will now list all the containers running in this virtual machine.

You could then, for example, prune all stopped containers inside this node (e.g. if there was a caching issue) using the command `$ docker system prune -a`

### Persistent volume claims

To see the status of persistent volume claims, run the command

`$ kubectl get pv` and `$ kubctl get pvc`

Look for the status of _Bound_

### Creating a Secret

This is done to store the Postgres database password. Run the following _imperative_ command to create a secret:

`$ kubectl create secret generic pgpassword --from-literal PGPASSWORD=<password>`

In our case we used the password _12345asdf_. To verify that the secret was successfully created, run the command

`$ kubectl get secrets`

### Ingress

Need to run the following commands for this project:

`$ kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/deploy/static/mandatory.yaml`

And then for minikube:

`$ minikube addons enable ingress`

### Minikube Dashboard

`$ minikube dashboard`

### Helm and Tiller

Create a new service account called tiller in the kube-system namespace

`$ kubectl create serviceaccount --namespace kube-system tiller`

Create a new clusterrolebinding with the role 'cluster-admin' and assign it to service account 'tiller'

`$ kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller`

***

## Google Cloud Cleanup

If you want to close down the Kubernetes cluster running on Google Cloud, do the following.  Remember, you are paying for the running cluster!

https://www.udemy.com/course/docker-and-kubernetes-the-complete-guide/learn/lecture/11684242#questions

## Local Environment Cleanup

To clean up some of the work done on the local machine. Remember, we have a running Kubernetes cluster, and we have also built a ton of images.

### Stopping Minikube

To stop Minikube, and the VM that it runs, run `minikube stop`.  You can bring your local cluster back online at any time by running `minikube start`.

### Stopping Running Containers

You might still have some containers running on your machine.  Try a `docker ps`.  You can then run `docker stop <container_id>` to clean up any running containers.

### Clearing the Build Cache

All the images that we built and ran during the course are cached on your local machine - they might be taking up to around 1GB of space.  You can clean these up by running `docker system prune`