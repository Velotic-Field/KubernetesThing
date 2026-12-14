# KubernetesThing

KubernetesThing is a ThingWorx proof of concept for listing Kubernetes pods and services, reading pod logs, and managing deployments through the Kubernetes API.

[Download Kube.zip](https://github.com/Velotic-Field/KubernetesThing/releases/download/v1.0.263/Kube.zip) from the [v1.0.263 pre-release](https://github.com/Velotic-Field/KubernetesThing/releases/tag/v1.0.263).

## Compatibility

The pre-release declares ThingWorx 8.0.0 as its minimum platform version and bundles Kubernetes Java client 4.0.0. Deployment creation uses `apps/v1beta1`, and scaling and deletion use `extensions/v1beta1`. Kubernetes 1.16 removed those Deployment APIs. [Kubernetes API migration guide](https://kubernetes.io/docs/reference/using-api/deprecation-guide/#v1-16)

## Install and connect

1. Import `Kube.zip` as a ThingWorx extension in Composer and create a Thing from the `Kube` Thing Template.
2. On the ThingWorx host, use a kubeconfig context with only the permissions needed for your test namespace. Start the proxy in the same network environment as ThingWorx so the extension can reach it at `http://127.0.0.1:8001`. [kubectl proxy reference](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_proxy/)

```sh
kubectl proxy --address=127.0.0.1 --port=8001
```

The pre-release uses the loopback address in its source. Its `ConnectionInfo` fields do not change the endpoint, credentials, or TLS settings. Keep the proxy bound to loopback and use this sample in an isolated test environment.

## Services

| Service | Purpose |
| --- | --- |
| `listPods` | Lists pods in a namespace. Pass a ThingWorx Data Shape with string fields `podName`, `podStatus`, `namespace`, `hostIP`, and `podIP`. |
| `listServices` | Lists services in a namespace. Pass a Data Shape with a string field named `serviceName`. |
| `getPodLogs` | Reads logs for a named pod. |
| `createDeployment` | Reads a trusted `apps/v1beta1` Deployment YAML file from the ThingWorx host and submits it to Kubernetes. |
| `scaleDeployment` | Changes the replica count of an existing Deployment through the legacy API. |
| `deleteExtensionDeployment` | Sends a request to delete an existing Deployment through the legacy API. |

A blank namespace uses `default`. Start with a read-only service such as `listPods`. In the published pre-release, a deployment service can return a success message even if Kubernetes rejects the request or the Deployment is missing. Verify the resulting state in Kubernetes.

## Build from source

Use JDK 8 and the Gradle wrapper. Run `./gradlew clean packageExtension` or `.\gradlew.bat clean packageExtension` on Windows. The build writes `zip/Kube.zip`.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
MIT License

Copyright (c) 2026 InnovatePro Management USA LLC d/b/a Velotic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
<!-- VELOTIC-LEGAL-END -->

The [original license notices](licenses/legacy-notices.txt) are retained for the bundled third-party components.
