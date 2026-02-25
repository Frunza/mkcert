# mkcert

## Goal

Learn how to generate local certificates that are trusted by your browser with `mkcert` and test it out in practice.

## Prerequisites

A `k8s` cluster.

## What we have

Depending on your cluster type, you may need to set up a load balancer. We will go with `MetalLB`. `MetalLB` in L2 mode works best on bare-metal or VM clusters that are connected to a real Layer-2 network. If you are using `kind` or another `Docker`-based cluster, additional networking configuration may be required for *LoadBalancer* services to work correctly.
Let's download `MetalLB` installation yaml:
```sh
curl -L -o metallb/metallb.yaml https://raw.githubusercontent.com/metallb/metallb/v0.14.5/config/manifests/metallb-native.yaml
```
Feel free to choose another version. You can look for what versions are available by navigating to *https://github.com/metallb/metallb/releases* in your browser.
Now we can apply it by running:
```sh
kubectl apply -f metallb/metallb.yaml
```
`MetalLB` needs an IP pool. Let's prepare a first draft for it:
```yaml
# metallb/metallb-ip-pool.yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: default-pool
  namespace: metallb-system
spec:
  addresses:
  - 1.2.3.100-1.2.3.120
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: default-advertisement
  namespace: metallb-system
spec:
  ipAddressPools:
  - default-pool
```
Now you have to make a change specific to your virtual machine. You need to change the addresses *1.2.3.100-1.2.3.120* with values that work for you.
If you are inside an `Ubuntu` virtual machine. You can call:
```sh
ip addr show ens18 | awk '/inet / && !/127.0.0.1/ {print $2}'
```
to get your IP and your the network size, which determines your available IP range. This can look like:
```sh
1.2.3.4/22
```
, where *1.2.3.4* is your IP and */22* is your the network size.
Depending on the network size, you can choose some IPs for the IP pool. Higher numbers, like greater than 100 are usually safe from DHCP. You also want to avoid a range that includes your virtual machine's IP, therefore in our case a range of *1.2.3.100-1.2.3.120* is a good choice; note that it does not include the virtual machine's IP *1.2.3.4*. This is a good part to ask someone or some AI if you are not confident :).
If you run a cluster over `docker`, like `kind` for example, you can run:
```sh
docker network inspect kind -f '{{(index .IPAM.Config 0).Subnet}}'
```
to get your IP and network size, and similarly find out a range that you can configure for the ip pool. If you get IPv6, you should change the ip pool to IPv4, since it works better with other tools.
Let's add the configuration:
```sh
kubectl apply -f metallb/metallb-ip-pool.yaml
```

Let's continue with a testing deployment:
```yaml
# testapp/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: testapp
  namespace: testapp
spec:
  replicas: 1
  selector:
    matchLabels:
      app: testapp
  template:
    metadata:
      labels:
        app: testapp
    spec:
      containers:
        - name: testapp
          image: hashicorp/http-echo:latest
          args:
            - "-text=Test App is Working!"
          ports:
          - containerPort: 5678
```
, a service:
```yaml
# testapp/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: testapp-service
  namespace: testapp
spec:
  selector:
    app: testapp
  ports:
    - name: http
      port: 80
      targetPort: 5678
```
, and a namespace:
```yaml
# testapp/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: testapp
```
If the yaml file is found in a directory named *testapp*, we can add it and other future yaml files to the cluster with the following command:
```sh
kubectl apply -f testapp
```

Let's go with `Gateway API` for the routing. `Gateway API` is not part of standard `k8s`, so we have to install it first. Its releases can be found at *https://github.com/kubernetes-sigs/gateway-api/releases*, so consider to use a version that works for your cluster. Let's download the standard install manifest:
```sh
curl -L -o gateway-api/gateway-api-standard.yaml https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.1/standard-install.yaml
```
Now we can apply them:
```sh
kubectl apply -f gateway-api/gateway-api-standard.yaml
```
Just as you need an ingress controller, in the case of `Gateway API` you need to install a *GatewayClass*. Let's stick with `nginx`, found at *https://github.com/nginx/nginx-gateway-fabric/releases*. Choose the correct version of `nginx-gateway-fabric` depending on your cluster. Let's first create a namespace:
```yaml
# nginx-gateway/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: nginx-gateway
```
, and apply it:
```sh
kubectl apply -f nginx-gateway
```
Let's install the `nginx-gateway-fabric` via `Helm`:
```sh
helm install ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric --version 2.4.2 -n nginx-gateway
```

Now we can create the required `Gateway API` resources. First of all, we must create a *Gateway*. This component defines an instance of traffic handling infrastructure, and therefore must point to the *GatewayClass* that implements this logic:
```yaml
# testapp/gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: gateway
  namespace: testapp
spec:
  gatewayClassName: nginx
  listeners:
  - name: http
    port: 80
    protocol: HTTP
    allowedRoutes:
      namespaces:
        from: Same
```
The last part to configure is some kind of a route. We will add a HTTP route:
```yaml
# testapp/HTTPRoute.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: testapp-route
  namespace: testapp
spec:
  parentRefs:
  - name: gateway
    namespace: testapp
  hostnames:
  - testapp.mycompany.com
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: testapp-service
      port: 80
```
Here we define where the hostname should point to, and what gateway we want to use. If we use some sort of global gateway, we have the option to specify its namespace. The matching is a also a bit more powerful, since it has types, and more types with various options can be added in time. Also note the name of the resource; since it is *HTTPRoute* we notice a pattern where some sort of transport protocol is added as a prefix to *Route*, so more of these will be implemented in time. Let's apply all of these:
```sh
kubectl apply -f testapp
```
To find out the address of the gateway, we can call:
```sh
kubectl get gateway gateway -n testapp
```
, which will return something like:
```sh
NAMESPACE   NAME      CLASS   ADDRESS          PROGRAMMED   AGE
testapp     gateway   nginx   172.18.255.200   True         37m
```
If the IP is empty, wait a bit and try again, or check if your environment returns a hostname instead of an IP.

Now we can get to testing. Let's get the address of a gateway in a programmatic way, and curl the hostname:
```sh
GATEWAY_ADDRESS=$(kubectl get gateway gateway -n testapp -o jsonpath='{.status.addresses[0].value}')
curl -H "Host: testapp.mycompany.com" http://${GATEWAY_ADDRESS}
```
This should return:
```sh
Test App is Working!
```

## Adding mkcert

First of all, we must install `mkcert` on our machine. We can find its releases at *https://github.com/FiloSottile/mkcert/releases*. Now let's download the binary:
```sh
curl -L https://github.com/FiloSottile/mkcert/releases/download/v1.4.4/mkcert-v1.4.4-linux-amd64 -o mkcert && chmod +x mkcert && sudo mv mkcert /usr/local/bin/
```
Consider changing the version to fit your needs. If you are running *MacOS*, you probably need the *darwin-arm64* version.
Now let's tell our browsers to trust certificates created by `mkcert`:
```sh
mkcert -install
```
The next step is to create a certificate for our application, so let's run:
```sh
mkcert -key-file key.pem -cert-file cert.pem testapp.mycompany.com
```
Now that we have the certificates, we can create a `k8s` secret:
```sh
kubectl -n testapp create secret tls testapp-tls --cert=cert.pem --key=key.pem --dry-run=client -o yaml > testapp/tls-secret.yaml
```
, and apply it:
```sh
kubectl apply -f testapp/tls-secret.yaml
```
Since now we have a certificate in the `k8s` cluster, we need to update our gateway:
```yaml
# testapp/gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: gateway
  namespace: testapp
spec:
  gatewayClassName: nginx
  listeners:
  - name: http
    port: 80
    protocol: HTTP
    allowedRoutes:
      namespaces:
        from: Same
  - name: https
    port: 443
    protocol: HTTPS
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        name: testapp-tls
    allowedRoutes:
      namespaces:
        from: Same
```
to listen to https also, and our route:
```yaml
# testapp/HTTPRoute.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: testapp-route
  namespace: testapp
spec:
  parentRefs:
  - name: gateway
    namespace: testapp
    kind: Gateway
    sectionName: https
  hostnames:
  - testapp.mycompany.com
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: testapp-service
      port: 80
```
to enable https.


Let's get to testing. First of all, let's retrieve the gateway address:
```sh
GATEWAY_ADDRESS=$(kubectl get gateway gateway -n testapp -o jsonpath='{.status.addresses[0].value}')
```
We can reuse this variable in future commands. Let's curl our application:
```sh
curl -k --resolve testapp.mycompany.com:443:${GATEWAY_ADDRESS} https://testapp.mycompany.com/
```
, which hould return:
```sh
Test App is Working!
```
The *curl* command can look simpler for you, if DNS is configured. If you are using a development environment, you will not be able to navigate to *https://testapp.mycompany.com* in the browser and confirm that everything is working, since your browser does not know who *testapp.mycompany.com* is. To bypass this, we can use `sslip.io`, so let's change the hostname to *testapp.${GATEWAY_ADDRESS}.sslip.io* and generate a new certificate:
```sh
mkcert -key-file key-pem -cert-file cert.pem "testapp.${GATEWAY_ADDRESS}.sslip.io"
```
Let's recreate the secret:
```sh
kubectl -n testapp create secret tls testapp-tls --cert=cert.pem --key=key.pem --dry-run=client -o yaml > testapp/tls-secret.yaml
```
, and apply it:
```sh
kubectl apply -f testapp/tls-secret.yaml
```
Since we changed the hostname, we also have to update the route:
```yaml
# testapp/HTTPRoute.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: testapp-route
  namespace: testapp
spec:
  parentRefs:
  - name: gateway
    namespace: testapp
    kind: Gateway
    sectionName: https
  hostnames:
  - testapp.172.18.255.200.sslip.io
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: testapp-service
      port: 80
```
, and apply it:
```sh
kubectl apply -f testapp/gateway.yaml -f testapp/HTTPRoute.yaml
```
Now we can open our browser and navigate to *https://testapp.172.18.255.200.sslip.io/* for example, to see the same message:
```sh
Test App is Working!
```

## Bonus content

Since we started out with a `Gateway API` implementation, and later we generated a certificate, we can now test the `Gateway API` feature to specify the namespace of the certificate. For example, we can use a common namespace named *certificates* to store all certificates, so that everyone can reference them in the same known namespace. Let's change the namespace of our certificate in the gateway:
```yaml
# testapp/gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: gateway
  namespace: testapp
spec:
  gatewayClassName: nginx
  listeners:
  - name: http
    port: 80
    protocol: HTTP
    allowedRoutes:
      namespaces:
        from: Same
  - name: https
    port: 443
    protocol: HTTPS
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        name: testapp-tls
        namespace: certificates
    allowedRoutes:
      namespaces:
        from: Same
```
, and reapply it:
```sh
kubectl apply -f testapp/gateway.yaml
```
If we now navigate to *https://testapp.172.18.255.200.sslip.io/* in the browser, we get:
```sh
This site can’t be reached
testapp.172.18.255.200.sslip.io refused to connect.
```
, so we broke it. This is expected, since there is no certificate in the *certificates* namespace. Let's re-create the `k8s` secret in the correct namespace:
```sh
kubectl -n certificates create secret tls testapp-tls --cert=cert.pem --key=key.pem --dry-run=client -o yaml > testapp/tls-secret.yaml
```
Let's create the new namespace:
```yaml
# certificates/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: certificates
```
, and apply it together with the secret:
```sh
kubectl apply -f certificates/namespace.yaml -f testapp/tls-secret.yaml
```
If we now navigate to *https://testapp.172.18.255.200.sslip.io/* in the browser, we get a message that the browser cannot connect to the server *https://testapp.172.18.255.200.sslip.io/*.
If we call:
```sh
kubectl -n testapp describe gateway gateway
```
, we get something like:
```sh
...
      Type:                  ResolvedRefs
      Last Transition Time:  2026-02-24T19:52:50Z
      Message:               Certificate ref to secret certificates/testapp-tls not permitted by any ReferenceGrant
...
```
, which tells us why this does not work. We need to configure extra permissions to access certificates from another namespace, so let's create a *ReferenceGrant*:
```yaml
# certificates/reference-grant-testapp.yaml
apiVersion: gateway.networking.k8s.io/v1beta1
kind: ReferenceGrant
metadata:
  name: allow-testapp-gateway-tls
  namespace: certificates
spec:
  from:
  - group: gateway.networking.k8s.io
    kind: Gateway
    namespace: testapp
  to:
  - group: ""
    kind: Secret
    name: testapp-tls
```
, and apply it:
```sh
kubectl apply -f certificates/reference-grant-testapp.yaml
```
If we now navigate to *https://testapp.172.18.255.200.sslip.io/* in the browser, we get the following:
```sh
Test App is Working!
```
, so we successfully configured the gateway to use a certificate from another namespace.

## Cleanup

If you followed along, run the command to clean everything up from the `k8s` cluster:
```sh
helm uninstall ngf -n nginx-gateway
kubectl delete -f testapp
kubectl delete -f certificates
kubectl delete -f gateway-api
kubectl delete -f metallb
kubectl delete -f nginx-gateway
```
