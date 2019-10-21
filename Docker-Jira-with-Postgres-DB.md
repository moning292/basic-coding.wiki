docker network create jiranet

docker run --name postgres -d --network jiranet -e "POSTGRES_USER=jira" -e "POSTGRES_PASSWORD=jellyfish" postgres:9.6.10


docker run -it --rm --network jiranet postgres:9.6.10 sh -c "exec createdb -E UNICODE -l C -T template0 jiradb -h postgres -p 5432 -U jira"

docker run -d --name jira --network jiranet -v jiravolume:/var/atlassian/jira -e "JIRA_DATABASE_URL=postgresql://jira@postgres/jiradb" -e "JIRA_DB_PASSWORD=jellyfish" -p 80:8080 blacklabelops/jira:7.11.0

==================================================
# How to Spin Up Jira Software Docker Container both version 7 and 8
docker network create jiranet

docker run --name postgres9610 -d --network jiranet -e "POSTGRES_USER=jira" -e "POSTGRES_PASSWORD=jellyfish" postgres:9.6.10


docker run -it --rm --network jiranet postgres:9.6.10 sh -c "exec createdb -E UNICODE -l C -T template0 jiradb -h postgres9610 -p 5432 -U jira"

docker run -d --name jira842 --network jiranet -v jira8volume:/var/atlassian/jira -e "JIRA_DATABASE_URL=postgresql://jira@postgres9610/jiradb" -e "JIRA_DB_PASSWORD=jellyfish" -p 80:8080 atlassian/jira-software:8.4.2-jdk8

docker run -d --name jira7110 --network jiranet -v jira8volume:/var/atlassian/jira -e "JIRA_DATABASE_URL=postgresql://jira@postgres9610/jiradb" -e "JIRA_DB_PASSWORD=jellyfish" -p 80:8080 cptactionhank/atlassian-jira-software:7.11.0

***
docker run --name jira1 --link jira-postgres:jira-postgres --detach --publish 8080:8080 cptactionhank/atlassian-jira-software:7.11.0


docker run --name postgres1 --publish 5432:5432 -d -e POSTGRES_DB=jiradb -e POSTGRES_USER=jiradbuser -e POSTGRES_PASSWORD=Mon4206292 postgres





docker run --name jira1 --link postgres2:postgres2 --detach --publish 8080:8080 cptactionhank/atlassian-jira-software:7.11.0




docker run --name postgres11 -e POSTGRES_PASSWORD=Mon4206292 -d postgres:9.6.10


docker run --name jira11 --link postgres11:postgres11 --detach --publish 8080:8080 cptactionhank/atlassian-jira-software:7.11.0




===================================
AAABjA0ODAoPeNp9kstuwjAQRff5CkvdtItEGKgQSJHaJl4EkYBIWjbdDGEAV+BEY4eWv28eIGh5L EeeO/fMHT8k64KNU8N4i/HeoPU8aPeY5yes3eJ9a0WIap3lOZIzkikqjWIhjcyUK6JETCfTIBZWV GznSOPlu0bSrs0tL1MGUhPBFt0UZOaobE64ghe1kNpZZTsHCutLEjgX0klB6Ro0+mDQrRhs3rI5t w7uyT7Heqw3DkMx9YLX0fFJ/OSS9mc6XkqPKCIEubnNEiPtkALffevOQjsM+sIeTqbCTmZepwHNK VsUqXGqwtbZ0nwDoVNOljt0DRV4r62EAg+VQWpa42KuU5J5HeRJfDvhK3e4lkS5ZGmiQKU30rjDe HGJg08ZyijwYxHZI97t9Nr9br8Zc7GUiNwrbdfdYgNUKZew0WiNaQVKaqjXjvwgtjzCuvr/DTYN1 EfJWPW2/yRTw+Qk9eEiPp5SHpb2LD7Ys8cKnjX0T58DJnawKWrDBvrirndCPyc4151mNvUvH7ott jAsAhRFc2l0QyiebsMH8bS/g5G/xV1fcwIUALbQMAnUg8nsV281f6GXUdGZMx8=X02j7


==================================
docker network create jiranet

docker run --name postgres -d --network jiranet -e "POSTGRES_USER=jira" -e "POSTGRES_PASSWORD=jellyfish" postgres:9.6.10


docker run -it --rm --network jiranet postgres:9.6.10 sh -c "exec createdb -E UNICODE -l C -T template0 jiradb -h postgres -p 5432 -U jira"

docker run -d --name jira --network jiranet -v jira8volume:/var/atlassian/jira -e "JIRA_DATABASE_URL=postgresql://jira@postgres/jiradb" -e "JIRA_DB_PASSWORD=jellyfish" -p 80:8080 blacklabelops/jira:7.11.0

==================================
docker network create jiranet2

docker run --name postgres2 -d --network jiranet2 -e "POSTGRES_USER=jira2" -e "POSTGRES_PASSWORD=jellyfish2" postgres:9.6.10


docker run -it --rm --network jiranet2 postgres:9.6.10 sh -c "exec createdb -E UNICODE -l C -T template0 jiradb2 -h postgres2 -p 5432 -U jira2"

docker run -d --name jira2 --network jiranet2 -v jiravolume:/var/atlassian/jira -e "JIRA_DATABASE_URL=postgresql://jira2@postgres2/jiradb2" -e "JIRA_DB_PASSWORD=jellyfish2" -p 80:8080 cptactionhank/atlassian-jira-software:7.11.0
==================================
docker network create jiranet

docker run --name postgres -d --network jiranet -e "POSTGRES_USER=jira" -e "POSTGRES_PASSWORD=jellyfish" postgres:9.6.10


docker run -it --rm --network jiranet postgres:9.6.10 sh -c "exec createdb -E UNICODE -l C -T template0 jiradb -h postgres -p 5432 -U jira"

docker run -d --name jira --network jiranet -v jira8volume:/var/atlassian/jira -e "JIRA_DATABASE_URL=postgresql://jira@postgres/jiradb" -e "JIRA_DB_PASSWORD=jellyfish" -p 80:8080 atlassian/jira-software:8.4.2-jdk8

docker run -d --name jira --network jiranet -v jira8volume:/var/atlassian/jira -e "JIRA_DATABASE_URL=postgresql://jira@postgres/jiradb" -e "JIRA_DB_PASSWORD=jellyfish" -p 80:8080 cptactionhank/atlassian-jira-software:7.11.0

==================================
docker network create jira8net

docker run --name postgres2 -d --network jira8net -e "POSTGRES_USER=jira2" -e "POSTGRES_PASSWORD=jellyfish2" postgres:9.6.10


docker run -it --rm --network jira8net postgres:9.6.10 sh -c "exec createdb -E UNICODE -l C -T template0 jiradb2 -h postgres2 -p 5432 -U jira2"

docker run -d --name jira842 --network jira8net -v jira8volume:/var/atlassian/jira -e "JIRA_DATABASE_URL=postgresql://jira2@postgres2/jiradb2" -e "JIRA_DB_PASSWORD=jellyfish2" -p 80:8080 atlassian/jira-software:8.4.2-jdk8

kubectl run --image=postgres:9.6.10 postgres-kube --env="POSTGRES_USER=jira" --env="POSTGRES_PASSWORD=jellyfish2"
kubectl exec -it postgres-kube-7fc9dfc4f-vbtdv -- sh -c "exec createdb -E UNICODE -l C -T template0 jiradb -h postgres-kube-7fc9dfc4f-vbtdv -p 5432 -U jira"
kubectl run --image=atlassian/jira-software:8.4.2-jdk8 jira842-kube --env "JIRA_DATABASE_URL=postgresql://jira@postgres-kube-7fc9dfc4f-vbtdv/jiradb" --env "JIRA_DB_PASSWORD=jellyfish2" --port=8080


kubectl expose deployment jira842-kube --port=80 --name=jira842-app


==============================================================================
docker volume create pgdata
docker run --name postgres -d -v pgdata:/var/lib/postgresql/data --network jiranet -e "POSTGRES_USER=jira" -e "POSTGRES_PASSWORD=jellyfish" postgres:9.6.10

docker run -it --rm --network jiranet postgres:9.6.10 sh -c "exec createdb -E UNICODE -l C -T template0 jiradb -h postgres -p 5432 -U jira"

docker exec -it postgres bash

