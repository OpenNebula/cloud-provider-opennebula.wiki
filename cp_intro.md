[//]: # ( vim: set wrap : )

# Overview

This repo is an implementation of [Kubernetes Cloud Provider Interface](https://github.com/kubernetes/kubernetes/tree/master/staging/src/k8s.io/cloud-provider) for OpenNebula environments.

The main reason for its existence is to support the [OpenNebula Cluster-API Provider](https://github.com/OpenNebula/cluster-api-provider-opennebula), but it also can be successfully deployed in [OneKE](https://github.com/OpenNebula/one-apps/wiki/oneke_quick) clusters.

Current implementation includes [Kubernetes Node Metadata](https://github.com/kubernetes/kubernetes/blob/3e431adb036999dc2c2aacc465a50698458d6e5a/staging/src/k8s.io/cloud-provider/cloud.go#L207-L223) management and [LoadBalancer Service](https://github.com/kubernetes/kubernetes/blob/3e431adb036999dc2c2aacc465a50698458d6e5a/staging/src/k8s.io/cloud-provider/cloud.go#L122-L173) support, cloud storage support is planned for future releases.
