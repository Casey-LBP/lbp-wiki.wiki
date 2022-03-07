#Aliases<br>
<br>
# kubectl pods<br>
`alias k='kubectl'`<br>
`alias kg='kubectl get'`<br>
`alias kgpod='kubectl get pod'`<br>
`alias kgall=kubectl get --all-namespaces all`<br>
`alias kdp='kubectl describe pod'`<br>
# kubectl apply<br>
`alias kap='kubectl apply'`<br>
# kubectl delete<br>
`alias krm='kubectl delete'`<br>
`alias krmf='kubectl delete -f'`<br>
# kubectl services<br>
`alias kgsvc='kubectl get service'`<br>
# kubectl deployments<br>
`alias kgdep='kubectl get deployments'`<br>
# kubectl misc<br>
`alias kl='kubectl logs'`<br>
`alias kei='kubectl exec -it'`<br>
========================================================================================================<br>
# Port-Forwarding a Pod<br>
<br>
# Let’s assume you have a pod running RMQ. To port-forward it:<br>
<br>
`function forward_rmq`<br>
  `kubectl port-forward rmq 15677:15672`<br>
`end`<br><br>
===============================================================================================================<br>
#Displaying Deployed Image<br>
<br>
# One of the commands I use the most. Sometimes, you want to know which image is currently deployed in your cluster. Easy!<br>
<br>
`function current_image`<br>
  `set image (kubectl get deployment my-deployment -o=jsonpath='{$.spec.template.spec.containers[:1].image}')`<br>
 ` printf "$image\n"`<br>
`end`<br>
====================================================================================================================<br>
# Monitoring Pods<br>
<br>
`function pod-logs`<br>
  `set pod_id (kubectl get pods -l app=my-app -o custom-columns=":metadata.name" | grep .)`<br>
  `kubectl logs -f "$pod_id"`<br>
`end`<br>
================================================================================================================<br>
# Deleting a Pod<br>
<br><br>
# Sad, but it happens:<br>
<br>
`function delete-my-pod`<br>
  `set pod_id (kubectl get pods -l app=my-app -o custom-columns=":metadata.name" | grep .)`<br>
  `kubectl delete pod "$pod_id"`<br>
`end`<br>
========================================================================================================================<br>
# Connecting to Your Favorite Pod<br>
<br>
# Let’s face it, you have a favorite pod and you occasionally get its shell and connect to it. <br>
# However, the pod’s ID will be changed if you’re managing it through a K8s deployment. <br>
# To avoid having to list all pods (kubectl get pods) and then exec to the desired pod, you can use:<br>
<br>
`function exec-my-pod`<br>
  `set pod_id (kubectl get pods -l app=my-app -o custom-columns=":metadata.name" | grep .)`<br>
  `kubectl exec -it "$pod_id" bash`<br>
`end`<br>
=====================================================================================================================<br>
# K8s Contexts<br>
<br>
# If you’re working with K8s, you probably have multiple contexts that you switch between during your day. <br>
# Having the following abbreviations will make your life a lot easier:<br>
<br>
`alias devkube "kubectl config use-context kube-dev-context`"<br>
`alias stgkube "kubectl config use-context kube-stg-context`"<br>
`alias prdkube "kubectl config use-context kube-prd-context"`<br>
# your other contexts<br>
=====================================================================================================================<br>
<br>
<br>
#Kubectl autocomplete<br>
#BASH<br>
<br>
`source <(kubectl completion bash)` # setup autocomplete in bash into the current shell, bash-completion package should be installed first.<br>
`echo "source <(kubectl completion bash)" >> ~/.bashrc` # add autocomplete permanently to your bash shell.<br>
<br>
# You can also use a shorthand alias for kubectl that also works with completion:<br>
<br>
`alias k=kubectl`<br>
`complete -F __start_kubectl k`<br>
<br>
# ZSH<br>
<br>
`source <(kubectl completion zsh)` # setup autocomplete in zsh into the current shell<br>
`echo "[[ $commands[kubectl] ]] && source <(kubectl completion zsh)" >> ~/.zshrc` # add autocomplete permanently to your zsh shell<br>
<br>
# Kubectl context and configuration<br>

# Set which Kubernetes cluster kubectl communicates with and modifies configuration information. See Authenticating Across Clusters with<br> #kubeconfig documentation for detailed config file information.<br>
<br>
`kubectl config view` # Show Merged kubeconfig settings.<br>
<br>
# use multiple kubeconfig files at the same time and view merged config<br>
`KUBECONFIG=~/.kube/config:~/.kube/kubconfig2 `<br>
<br>
`kubectl config view`<br>
<br>
# get the password for the e2e user<br>
`kubectl config view -o jsonpath='{.users[?(@.name == "e2e")].user.password}'`<br>

`kubectl config view -o jsonpath='{.users[].name}'` # display the first user<br>
`kubectl config view -o jsonpath='{.users[*].name}'` # get a list of users<br>
`kubectl config get-contexts` # display list of contexts <br>
`kubectl config current-context` # display the current-context<br>
`kubectl config use-context my-cluster-name` # set the default context to my-cluster-name<br>
<br>
# add a new user to your kubeconf that supports basic auth<br>
`kubectl config set-credentials kubeuser/foo.kubernetes.com --username=kubeuser --password=kubepassword`<br>
<br>
# permanently save the namespace for all subsequent kubectl commands in that context.<br>
`kubectl config set-context --current --namespace=ggckad-s2`<br>
<br>
# set a context utilizing a specific username and namespace.<br>
`kubectl config set-context gce --user=cluster-admin --namespace=foo \`<br>
  `&& kubectl config use-context gce`<br>
<br>
`kubectl config unset users.foo`                       # delete user foo<br>

# short alias to set/show context/namespace (only works for bash and bash-compatible shells, current context to be set before using kn to set #namespace) <br>
``alias kx='f() { [ "" ] && kubectl config use-context  || kubectl config current-context ; } ; f'``<br>
``alias kn='f() { [ "" ] && kubectl config set-context --current --namespace  || kubectl config view --minify | grep namespace | cut -d" "-f6 ; } ; f'``<br>
<br>
<br>
`Kubectl apply`<br>

apply manages applications through files defining Kubernetes resources. It creates and updates resources in a cluster through running kubectl apply. This is the recommended way of managing Kubernetes applications on production. See Kubectl Book.<br>
==================================================================================<br>
<br>
Creating objects<br>

Kubernetes manifests can be defined in YAML or JSON. The file extension .yaml, .yml, and .json can be used.<br>

`kubectl apply -f ./my-manifest.yaml` # create resource(s)<br>
`kubectl apply -f ./my1.yaml -f ./my2.yaml` # create from multiple files<br>
`kubectl apply -f ./dir`# create resource(s) in all manifest files in dir<br>
`kubectl apply -f https://git.io/vPieo`# create resource(s) from url<br>
`kubectl create deployment nginx --image=nginx`# start a single instance of nginx<br>
<br>
# create a Job which prints "Hello World"<br>
`kubectl create job hello --image=busybox -- echo "Hello World"` <br>
<br>
# create a CronJob that prints "Hello World" every minute<br>
`kubectl create cronjob hello --image=busybox   --schedule="*/1 * * * *" -- echo "Hello World"`<br>
<br>
`kubectl explain pods`# get the documentation for pod manifests<br>
<br>
# Create multiple YAML objects from stdin<br>
`cat <<EOF | kubectl apply -f -`<br>
`apiVersion: v1`<br>
`kind: Pod`<br>
`metadata:`<br>
  `name: busybox-sleep`<br>
`spec:`<br>
  `containers:`<br>
  `- name: busybox`<br>
    `image: busybox`<br>
    `args:`<br>
    `- sleep`<br>
    `- "1000000"`<br>
`---`<br>
`apiVersion: v1`<br>
`kind: Pod`<br>
`metadata:`<br>
  `name: busybox-sleep-less`<br>
`spec:`<br>
  `containers:`<br>
  `- name: busybox`<br>
    `image: busybox`<br>
    `args:`<br>
    `- sleep`<br>
    `- "1000"`<br>
`EOF`<br>
<br>
# Create a secret with several keys<br>
`cat <<EOF | kubectl apply -f -`<br>
`apiVersion: v1`<br>
`kind: Secret`<br>
`metadata:`<br>
  `name: mysecret`<br>
`type: Opaque`<br>
`data:`<br>
  `password: $(echo -n "s33msi4" | base64 -w0)`<br>
  `username: $(echo -n "jane" | base64 -w0)`<br>
`EOF`<br>
<br>
Viewing, finding resources<br>
<br>
# Get commands with basic output<br>
`kubectl get services` # List all services in the namespace<br>
`kubectl get pods --all-namespaces`# List all pods in all namespaces<br>
`kubectl get pods -o wide`# List all pods in the current namespace, with more details<br>
`kubectl get deployment my-dep`# List a particular deployment<br>
`kubectl get pods`# List all pods in the namespace<br>
`kubectl get pod my-pod -o yaml`# Get a pod's YAML<br>
<br>
# Describe commands with verbose output<br>
`kubectl describe nodes my-node`<br>
`kubectl describe pods my-pod`<br>
<br>
# List Services Sorted by Name<br>
`kubectl get services --sort-by=.metadata.name`<br>
<br>
# List pods Sorted by Restart Count<br>
`kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'`<br>
<br>
# List PersistentVolumes sorted by capacity<br>
`kubectl get pv --sort-by=.spec.capacity.storage`<br>
<br>
# Get the version label of all pods with label app=cassandra<br>
`kubectl get pods --selector=app=cassandra -o \`<br>
  `jsonpath='{.items[*].metadata.labels.version}'`<br>
<br>
# Retrieve the value of a key with dots, e.g. 'ca.crt'<br>
`kubectl get configmap myconfig \`<br>
  `-o jsonpath='{.data.ca\.crt}'`<br>
<br>
# Get all worker nodes (use a selector to exclude results that have a label<br>
# named 'node-role.kubernetes.io/master')<br>
`kubectl get node --selector='!node-role.kubernetes.io/master'`<br>
<br>
# Get all running pods in the namespace<br>
`kubectl get pods --field-selector=status.phase=Running`<br>
<br>
# Get ExternalIPs of all nodes<br>
`kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="ExternalIP")].address<br>}'`<br>
<br>
# List Names of Pods that belong to Particular RC<br>
# "jq" command useful for transformations that are too complex for jsonpath, it can be found at https://stedolan.github.io/jq/<br>
`sel=${$(kubectl get rc my-rc --output=json | jq -j '.spec.selector | to_entries | .[] | "\(.key)=\(.value),"')%?}`<br>
`echo $(kubectl get pods --selector=$sel --output=jsonpath={.items..metadata.name})`<br>
<br>
# Show labels for all pods (or any other Kubernetes object that supports labelling)<br>
`kubectl get pods --show-labels`<br>
<br><br>
# Check which nodes are ready<br>
`JSONPATH='{range .items[*]}{@.metadata.name}:{range @.status.conditions[*]}{@.type}={@.status};{end}{end}' \`<br>
 `&& kubectl get nodes -o jsonpath="$JSONPATH" | grep "Ready=True"`<br>
<br>
# Output decoded secrets without external tools<br>
`kubectl get secret my-secret -o go-template='{{range $k,$v := .data}}{{"### "}}{{$k}}{{"\n"}}{{$v|base64decode}}{{"\n\n"}}{{end}}'`<br>
<br>
# List all Secrets currently in use by a pod<br>
`kubectl get pods -o json | jq '.items[].spec.containers[].env[]?.valueFrom.secretKeyRef.name' | grep -v null | sort | uniq`<br>
<br>
# List all containerIDs of initContainer of all pods<br>
# Helpful when cleaning up stopped containers, while avoiding removal of initContainers.<br>
`kubectl get pods --all-namespaces -o jsonpath='{range .items[*].status.initContainerStatuses[*]}{.containerID}{"\n"}{end}' | cut -d/ -f3`<br>
<br>
# List Events sorted by timestamp<br>
`kubectl get events --sort-by=.metadata.creationTimestamp`<br>
<br>
# Compares the current state of the cluster against the state that the cluster would be in if the manifest was applied.<br>
`kubectl diff -f ./my-manifest.yaml`<br>
<br>
# Produce a period-delimited tree of all keys returned for nodes<br>
# Helpful when locating a key within a complex nested JSON structure<br>
`kubectl get nodes -o json | jq -c 'paths|join(".")'`<br>
<br>
# Produce a period-delimited tree of all keys returned for pods, etc<br>
`kubectl get pods -o json | jq -c 'paths|join(".")'`<br>
<br>
# Produce ENV for all pods, assuming you have a default container for the pods, default namespace and the `env` command is supported.<br>
# Helpful when running any supported command across all pods, not just `env`<br>
`for pod in $(kubectl get po --output=jsonpath={.items..metadata.name}); do echo $pod && kubectl exec -it $pod -- env; done`<br>
<br>
Updating resources<br>
<br>
`kubectl set image deployment/frontend www=image:v2` # Rolling update "www" containers of "frontend" deployment, updating the `image`<br>
`kubectl rollout history deployment/frontend`           # Check the history of deployments including the revision <br>
`kubectl rollout undo deployment/frontend  `            # Rollback to the previous deployment<br>
`kubectl rollout undo deployment/frontend --to-revision=2`# Rollback to a specific revision<br>
`kubectl rollout status -w deployment/frontend `    # Watch rolling update status of "frontend" deployment until completion<br>
`kubectl rollout restart deployment/frontend `   # Rolling restart of the "frontend" deployment<br>
<br>
<br>
`cat pod.json | kubectl replace -f - `                             # Replace a pod based on the JSON passed into std<br>
<br>
# Force replace, delete and then re-create the resource. Will cause a service outage.<br>
`kubectl replace --force -f ./pod.json`<br>
<br>
# Create a service for a replicated nginx, which serves on port 80 and connects to the containers on port 8000<br>
`kubectl expose rc nginx --port=80 --target-port=8000`<br>
<br>
# Update a single-container pod's image version (tag) to v4<br>
`kubectl get pod mypod -o yaml | sed 's/\(image: myimage\):.*$/\1:v4/' | kubectl replace -f -`<br>
<br>
`kubectl label pods my-pod new-label=awesome `                     # Add a Label<br>
`kubectl annotate pods my-pod icon-url=http://goo.gl/XXBTWq`       # Add an annotation<br>
`kubectl autoscale deployment foo --min=2 --max=10`                # Auto scale a deployment "foo"<br>
<br>
Patching resources<br>
<br>
# Partially update a node<br>
`kubectl patch node k8s-node-1 -p '{"spec":{"unschedulable":true}}'`<br>
<br>
# Update a container's image; spec.containers[*].name is required because it's a merge key<br>
`kubectl patch pod valid-pod -p '{"spec":{"containers":[{"name":"kubernetes-serve-hostname","image":"new image"}]}}'`<br>
<br>
# Update a container's image using a json patch with positional arrays<br>
`kubectl patch pod valid-pod --type='json' -p='[{"op": "replace", "path": "/spec/containers/0/image", "value":"new image"}]'`<br>
<br>
# Disable a deployment livenessProbe using a json patch with positional arrays<br>
`kubectl patch deployment valid-deployment  --type json   -p='[{"op": "remove", "path": "/spec/template/spec/containers/0/livenessProbe"}]'`<br>
<br>
# Add a new element to a positional array<br>
`kubectl patch sa default --type='json' -p='[{"op": "add", "path": "/secrets/1", "value": {"name": "whatever" } }]'`<br>
<br>
Editing resources<br>
<br>
Edit any API resource in your preferred editor.<br>
<br>
`kubectl edit svc/docker-registry `                     # Edit the service named docker-registry<br>
`KUBE_EDITOR="nano" kubectl edit svc/docker-registry`   # Use an alternative editor<br>
<br>
Scaling resources<br><br>
<br>
`kubectl scale --replicas=3 rs/foo `                                # Scale a replicaset named 'foo' to 3<br>
`kubectl scale --replicas=3 -f foo.yaml`                            # Scale a resource specified in "foo.yaml" to 3<br>
`kubectl scale --current-replicas=2 --replicas=3 deployment/mysql`  # If the deployment named mysql's current size is 2, scale mysql to 3<br>
`kubectl scale --replicas=5 rc/foo rc/bar rc/baz`                   # Scale multiple replication controllers<br>
<br>
Deleting resources<br><br>
<br>
`kubectl delete -f ./pod.json`                                      # Delete a pod using the type and name specified in pod.json<br>
`kubectl delete pod unwanted --now `                                # Delete a pod with no grace period<br>
`kubectl delete pod,service baz foo`                                # Delete pods and services with same names "baz" and "foo"<br>
`kubectl delete pods,services -l name=myLabel`                      # Delete pods and services with label name=myLabel<br>
`kubectl -n my-ns delete pod,svc --all`                             # Delete all pods and services in namespace my-ns,<br>
# Delete all pods matching the awk pattern1 or pattern2<br>
`kubectl get pods  -n mynamespace --no-headers=true | awk '/pattern1|pattern2/{print }' | xargs  kubectl delete -n mynamespace pod`<br>
<br><br>
Interacting with running Pods<br><br>
<br>
`kubectl logs my-pod `                                # dump pod logs (stdout)<br>
`kubectl logs -l name=myLabel`                        # dump pod logs, with label name=myLabel (stdout)<br>
`kubectl logs my-pod --previous`                      # dump pod logs (stdout) for a previous instantiation of a container<br>
`kubectl logs my-pod -c my-container`                 # dump pod container logs (stdout, multi-container case)<br>
`kubectl logs -l name=myLabel -c my-container`        # dump pod logs, with label name=myLabel (stdout)<br>
`kubectl logs my-pod -c my-container --previous`      # dump pod container logs (stdout, multi-container case) for a previous<br> instantiation<br> of a container
`kubectl logs -f my-pod`                              # stream pod logs (stdout)<br>
`kubectl logs -f my-pod -c my-container`              # stream pod container logs (stdout, multi-container case)<br>
`kubectl logs -f -l name=myLabel --all-containers`    # stream all pods logs with label name=myLabel (stdout)<br>
`kubectl run -i --tty busybox --image=busybox -- sh`  # Run pod as interactive shell<br>
`kubectl run nginx --image=nginx -n mynamespace`      # Start a single instance of nginx pod in the namespace of mynamespace<br>
`kubectl run nginx --image=nginx`                     # Run pod nginx and write its spec into a file called pod.yaml<br>
`--dry-run=client -o yaml > pod.yaml`<br>
<br><br>
`kubectl attach my-pod -i`                            # Attach to Running Container<br>
`kubectl port-forward my-pod 5000:6000`               # Listen on port 5000 on the local machine and forward to port 6000 on my-pod<br>
`kubectl exec my-pod -- ls /`                         # Run command in existing pod (1 container case)<br>
`kubectl exec --stdin --tty my-pod -- /bin/sh`        # Interactive shell access to a running pod (1 container case) <br>
`kubectl exec my-pod -c my-container -- ls / `        # Run command in existing pod (multi-container case)<br>
`kubectl top pod POD_NAME --containers`               # Show metrics for a given pod and its containers<br>
`kubectl top pod POD_NAME --sort-by=cpu`              # Show metrics for a given pod and sort it by 'cpu' or 'memory'<br>
<br>
Copy files and directories to and from containers<br>
<br>
`kubectl cp /tmp/foo_dir my-pod:/tmp/bar_dir`            # Copy /tmp/foo_dir local directory to /tmp/bar_dir in a remote pod in the current namespace<br>
`kubectl cp /tmp/foo my-pod:/tmp/bar -c my-container`    # Copy /tmp/foo local file to /tmp/bar in a remote pod in a specific container<br>
`kubectl cp /tmp/foo my-namespace/my-pod:/tmp/bar`       # Copy /tmp/foo local file to /tmp/bar in a remote pod in namespace my-namespace<br>
`kubectl cp my-namespace/my-pod:/tmp/foo /tmp/bar`       # Copy /tmp/foo from a remote pod to /tmp/bar locally<br>
<br>
Note: kubectl cp requires that the 'tar' binary is present in your container image. If 'tar' is not present,kubectl cp will fail. For <br>advanced use cases, such as symlinks, wildcard expansion or file mode preservation consider using kubectl exec.<br>

`tar cf - /tmp/foo | kubectl exec -i -n my-namespace my-pod -- tar xf - -C /tmp/bar`           # Copy /tmp/foo local file to /tmp/bar in a <br>`remote pod in namespace my-namespace`
`kubectl exec -n my-namespace my-pod -- tar cf - /tmp/foo | tar xf - -C /tmp/bar`    # Copy /tmp/foo from a remote pod to /tmp/bar locally<br>

Interacting with Deployments and Services<br>

`kubectl logs deploy/my-deployment`                         # dump Pod logs for a Deployment (single-container case)<br>
`kubectl logs deploy/my-deployment -c my-container`         # dump Pod logs for a Deployment (multi-container case)<br>
<br>
`kubectl port-forward svc/my-service 5000`                  # listen on local port 5000 and forward to port 5000 on Service backend<br>
`kubectl port-forward svc/my-service 5000:my-service-port`  # listen on local port 5000 and forward to Service target port with name <br>
`<my-service-port>`
<br>
`kubectl port-forward deploy/my-deployment 5000:6000`       # listen on local port 5000 and forward to port 6000 on a Pod created by ``<my-`deployment>`<br>
`kubectl exec deploy/my-deployment -- ls`                   # run command in first Pod and first container in Deployment (single- or multi-`container cases)`<br>
<br>
Interacting with Nodes and cluster<br>
<br>
`kubectl cordon my-node`                                                # Mark my-node as unschedulable<br>
`kubectl drain my-node `                                                # Drain my-node in preparation for maintenance<br>
`kubectl uncordon my-node`                                              # Mark my-node as schedulable<br>
`kubectl top node my-node`                                              # Show metrics for a given node<br>
`kubectl cluster-info`                                                  # Display addresses of the master and services<br>
`kubectl cluster-info dump`                                             # Dump current cluster state to stdout<br>
`kubectl cluster-info dump --output-directory=/path/to/cluster-state`   # Dump current cluster state to /path/to/cluster-state<br>
<br>
# If a taint with that key and effect already exists, its value is replaced as specified.<br>
`kubectl taint nodes foo dedicated=special-user:NoSchedule`<br>
<br>
Resource types<br>
<br>
List all supported resource types along with their shortnames, API group, whether they are namespaced, and Kind:<br>
<br>
`kubectl api-resources`<br>
<br>
Other operations for exploring API resources:<br>

`kubectl api-resources --namespaced=true`      # All namespaced resources<br>
`kubectl api-resources --namespaced=false`     # All non-namespaced resources<br>
`kubectl api-resources -o name `               # All resources with simple output (only the resource name)<br>
`kubectl api-resources -o wide`                # All resources with expanded (aka "wide") output<br>
`kubectl api-resources --verbs=list,get`       # All resources that support the "list" and "get" request verbs<br>
`kubectl api-resources --api-group=extensions` # All resources in the "extensions" API group<br>
<br>
Formatting output<br>
<br>
#To output details to your terminal window in a specific format, add the -o (or --output) flag to a supported kubectl command.<br>
#Output format 	Description<br>
`-o=custom-columns=<spec>` 	        #Print a table using a comma separated list of custom columns<br>
`-o=custom-columns-file=<filename>` 	#Print a table using the custom columns template in the <filename> file<br>
`-o=json` 	                        #Output a JSON formatted API object<br>
`-o=jsonpath=<template>` 	        #Print the fields defined in a jsonpath expression<br>
`-o=jsonpath-file=<filename>` 	        #Print the fields defined by the jsonpath expression in the <filename> file<br>
`-o=name `	                        #Print only the resource name and nothing else<br>
`-o=wide` 	                        #Output in the plain-text format with any additional information, and for pods, the node name is<br> <br>included<br>
`-o=yaml` 	                        #Output a YAML formatted API object<br>
<br>
Examples using -o=custom-columns:<br>
<br>
# All images running in a cluster<br>
`kubectl get pods -A -o=custom-columns='DATA:spec.containers[*].image'`<br>
<br>
# All images running in namespace: default, grouped by Pod<br>
`kubectl get pods --namespace default --output=custom-columns="NAME:.metadata.name,IMAGE:.spec.containers[*].image"`<br>
<br>
 # All images excluding "k8s.gcr.io/coredns:1.6.2"<br>
`kubectl get pods -A -o=custom-columns='DATA:spec.containers[?(@.image!="k8s.gcr.io/coredns:1.6.2")].image'`<br>
<br><br>
# All fields under metadata regardless of name<br>
`kubectl get pods -A -o=custom-columns='DATA:metadata.*'`<br>
<br>
More examples in the kubectl reference documentation.<br>
`Kubectl output verbosity and debugging`<br>
<br>
Kubectl verbosity is controlled with the -v or --v flags followed by an integer representing the log level. General Kubernetes logging<br> <br>conventions and the associated log levels are described here.<br>
Verbosity 	#Description<br>
`--v=0` 	#Generally useful for this to always be visible to a cluster operator.<br>
`--v=1 `	#A reasonable default log level if you don't want verbosity.<br>
`--v=2` 	#Useful steady state information about the service and important log messages that may correlate to significant changes<br> in<br> the system. This is the recommended default log level for most systems.<br>
`--v=3` 	#Extended information about changes.<br>
`--v=4 `	#Debug level verbosity.<br>
`--v=5` 	#Trace level verbosity.<br>
`--v=6` 	#Display requested resources.<br>
`--v=7` 	#Display HTTP request headers.<br>
`--v=8` 	#Display HTTP request contents.<br>
`--v=9` 	#Display HTTP request contents without truncation of contents.<br>
