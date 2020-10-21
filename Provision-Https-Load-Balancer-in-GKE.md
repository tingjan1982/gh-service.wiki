## Create a NodePort Service

`kubectl expose deployment gh-service --name gh-service-nodeport --type NodePort --port 80 --target-port 8080`

## Create Secret

Install certbot

`brew install certbot`

Create SSL Certificate

`certbot -d api.geekhub.tw --work-dir . --manual --logs-dir . --config-dir . --preferred-challenges dns certonly`

cat privkey.pem | base64

cat fullchain.pem | base64

Run kubectl apply command on the following content:

`kubectl apply -f \<filename\>

```
apiVersion: v1
kind: Secret
metadata:
  name: gh-secret-tls
  namespace: default
data:
  tls.crt: <base 64 encoded certificate>
  tls.key: <base 64 encoded private key>
type: kubernetes.io/tls
```

https://estl.tech/configuring-https-to-a-web-service-on-google-kubernetes-engine-2d71849520d

https://cloud.google.com/kubernetes-engine/docs/concepts/ingress-xlb#setting_up_https_tls_between_client_and_load_balancer


Create a HTTPS Ingress Service

Run kubectl apply command on the following file content to create Ingress service.

`kubectl apply -f \<filename\>

```
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: gh-ingress
spec:
  tls:
    - secretName: gh-secret-tls
  backend:
    serviceName: gh-service-nodeport
    servicePort: 80
```

https://cloud.google.com/kubernetes-engine/docs/tutorials/http-balancer

https://cloud.google.com/kubernetes-engine/docs/how-to/load-balance-ingress#using-gcloud-config

## Renew Certbot Certificate

`certbot certonly -d api.geekhub.tw --config-dir . --work-dir . --logs-dir . --manual --preferred-challenge dns`

Delete existing secret

`kubectl delete secret gh-secret-tls`

Create secret again

`kubectl apply -f gh-secret.yml`

Update Ingress

`kubectl delete ingress gh-ingress`

`kubectl apply -f gh-ingress.yml`

## Resources

Difference between Various GKE Services

https://medium.com/google-cloud/kubernetes-nodeport-vs-loadbalancer-vs-ingress-when-should-i-use-what-922f010849e0