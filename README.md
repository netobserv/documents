# Documents

This repo contains various documents related to NetObserv.

## Get started

The easiest way to get started is to use the [NetObserv Operator](https://github.com/netobserv/netobserv-operator) that deploys all the components for you. It is available as a Helm chart (see on [ArtifactHub](https://artifacthub.io/packages/helm/netobserv/netobserv-operator)).

The [CLI](https://github.com/netobserv/netobserv-cli) offers a different approach for on-demand monitoring. It relies on the same building blocks as the operator, but does not require it to be installed.

You may also be interested in reading our [blog articles](https://netobserv.io/).

## Other links

- [Blogs](https://netobserv.io/): Blog articles
- [Examples](./examples/): Various example configurations
- [Hack](./hack/): Hack scripts
- [ACM](./acm.md): Setup Advanced Cluster Management with NetObserv metrics
- [Loki config](./loki_config.md): Custom Loki Configuration for NetObserv
- [Loki microservices](./loki_microservices.md): Scalable loki deployment
- [Loki operator](./loki_operator.md): Deploying NetObserv with the Loki Operator
- [OpenTelemetry](./OpenTelemetry.md): How to setup a test environment for otlp.
- [Sample apps](./sample_apps.md): a few suggestions to generate traffic, useful for testing NetObserv.
- [Profiling](./profiling.md): a quick introduction on profiling netobserv components
- [UDN](./examples/udn/README.md): some examples for UDN testing, ovn-k's User Defined Networks.
