Provision Google Cloud Platform using Docker

Pull latest cloud sdk docker image

`docker pull google/cloud-sdk:alpine`

Login

`docker run -it --name gcloud-geekhub google/cloud-sdk:alpine gcloud auth login`

Start the cloud sdk container that keeps contextual information on your account

`docker start gcloud-geekhub`

Set project

`docker exec -it gcloud-geekhub gcloud config project gothic-dreamer-271402`

Set zone

`docker exec -it gcloud-geekhub gcloud config compute/zone asia-east1-b`

Create Service Account Key

` docker exec -it gcloud-geekhub gcloud iam service-accounts keys create ~/gh-test-service-account.json --iam-account=gh-test-service-account@gothic-dreamer-271402.iam.gserviceaccount.com`

Create Service Account

``

Install kubectl

`docker exec -it gcloud-geekhub gcloud components install kubectl`


Encrypt files using Travis (reference: https://docs.travis-ci.com/user/encrypting-files/)

`travis encrypt-file <file to encrypt> --add`

