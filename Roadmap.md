# 2018 Roadmap

## Better end-user experience
* YAML support to describe services/task
* Improvements to give feedback while deploying (+ earlier failures when possible)

## Kubernetes support
* Kubernetes will be added next to AWS ECS
  * Deploy based on JSON
  * Parameter store support (using kube2iam / kiam)
  * Task support
  * autoscaling (pod autoscaling + node autoscaling)

## Multi-cloud support
* Currently AWS is supported, looking to expand this further once Kubernetes support is added
* Mainly, more backends will need to be supported (currently only dynamodb is supported)