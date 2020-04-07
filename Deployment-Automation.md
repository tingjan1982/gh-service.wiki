# Provision Google Cloud Platform using Docker

## Pull latest cloud sdk docker image

`docker pull google/cloud-sdk:alpine`

## Create a GCloud Docker Container

`sudo docker run -it --name gh-cloud -v /Users/jlin/IdeaProjects/gh-service:/source google/cloud-sdk:alpine ash`

This will start a docker container with the specified mount volumes with a shell prompt (ash for alpine shell)

Note: now run the following commands inside the docker container

## Login with Service Account

`gcloud auth activate-service-account gh-travis-ci-service-account@gothic-dreamer-271402.iam.gserviceaccount.com --key-file /source/gothic-dreamer-271402-bfe27e1015cc.json`

## Set Project

`gcloud config set project gothic-dreamer-271402`

## Set Compute Zone

`gcloud config set compute/zone asia-east1-b`

## Install kubectl

`gcloud components install kubectl`

## Connect to the GKE Cluster

gcloud container clusters get-credentials gh-cluster --zone asia-east1-b --project gothic-dreamer-271402

Encrypt files using Travis (reference: https://docs.travis-ci.com/user/encrypting-files/)

`travis encrypt-file <file to encrypt> --add`


## Create Service Account Key

` docker exec -it gcloud-geekhub gcloud iam service-accounts keys create ~/gh-test-service-account.json --iam-account=gh-test-service-account@gothic-dreamer-271402.iam.gserviceaccount.com`

Create Service Account

``
