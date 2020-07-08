## Setup Postgres (https://hub.docker.com/_/postgres/)       

Pull the alpine vesion of the Postgres Docker image:

`sudo docker pull postgres:alpine`

Run the Postgres container with some configuration parameters:

`sudo docker run --name gh-service-postgres -e POSTGRES_PASSWORD=%90nw3Uhw -e POSTGRES_DB=gh-service -p 5432:5432 -d postgres:alpine`

Verify the database connection by launching a psql client:

`sudo docker run -it --rm --link gh-service-postgres:postgres postgres:alpine psql -h postgres -U postgres -d gh-service`
