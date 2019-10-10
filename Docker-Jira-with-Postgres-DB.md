docker network create jiranet

docker run --name postgres -d --network jiranet -e "POSTGRES_USER=jira" -e "POSTGRES_PASSWORD=jellyfish" postgres:9.6.10


docker run -it --rm --network jiranet postgres:9.6.10 sh -c "exec createdb -E UNICODE -l C -T template0 jiradb -h postgres -p 5432 -U jira"

docker run -d --name jira --network jiranet -v jiravolume:/var/atlassian/jira -e "JIRA_DATABASE_URL=postgresql://jira@postgres/jiradb" -e "JIRA_DB_PASSWORD=jellyfish" -p 80:8080 blacklabelops/jira:7.11.0

