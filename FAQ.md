## Why do I need Bedrock?

Bedrock is a set of automation, tooling and infrastructure for deploying production-level Kubernetes clusters with a GitOps flow. The goal is to make development teams productive through automating DevOps best practices through Continuous Integration and Continuous Delivery. As a developer, a commit into application code will pass through the GitOps pipeline and end up in production Kubernetes cluster with a single approval click or code commit. 

## How does Bedrock automate deployment and make sure clusters are upto date? 

Bedrock uses [Flux](https://github.com/weaveworks/flux) to synchronize all manifests in a repository with a Kubernetes cluster and monitors container registries for new images while updating the manifests accordingly. We also include alerting using [Prometheus](https://prometheus.io/) which would help monitor the deployments in case of any issues.

## How do I use an orchestrator besides Azure DevOps? 

Bedrock at the moment is setup to work end-to-end with Azure DevOps, but plans are in place to support Travis, CircleCI, Jenkins, Spinnaker, Tekton and Brigade. We're also welcoming pull requests for anything that is currently not supported.

## What is a high level definition (HLD)?

High level definition is a description of the Kubernetes deployment which includes dependencies on microservices and any external infrastructure (stacks) they consume. We use a tool called [Fabrikate](https://github.com/Microsoft/Fabrikate) to install dependencies specified in this high level definition and create the Kubernetes manifest yaml definitions that are necessary to setup the cluster. 


