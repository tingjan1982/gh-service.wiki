Create a NodePort Service

`kubectl expose deployment gh-service --name gh-service-nodeport --type NodePort --port 80 --target-port 8080`

Create an Ingress Service

https://cloud.google.com/kubernetes-engine/docs/tutorials/http-balancer
https://cloud.google.com/kubernetes-engine/docs/how-to/load-balance-ingress#using-gcloud-config

Configure Https on Ingress

**https://estl.tech/configuring-https-to-a-web-service-on-google-kubernetes-engine-2d71849520d**
https://cloud.google.com/kubernetes-engine/docs/concepts/ingress-xlb#setting_up_https_tls_between_client_and_load_balancer


## Resources

Difference between Various GKE Services

https://medium.com/google-cloud/kubernetes-nodeport-vs-loadbalancer-vs-ingress-when-should-i-use-what-922f010849e0