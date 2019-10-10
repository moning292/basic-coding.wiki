docker network create jiranet

docker run --name postgres -d --network jiranet -e "POSTGRES_USER=jira" -e "POSTGRES_PASSWORD=jellyfish" postgres:9.6.10


docker run -it --rm --network jiranet postgres:9.6.10 sh -c "exec createdb -E UNICODE -l C -T template0 jiradb -h postgres -p 5432 -U jira"

docker run -d --name jira --network jiranet -v jiravolume:/var/atlassian/jira -e "JIRA_DATABASE_URL=postgresql://jira@postgres/jiradb" -e "JIRA_DB_PASSWORD=jellyfish" -p 80:8080 blacklabelops/jira:7.11.0

AAABjA0ODAoPeNp9kstuwjAQRff5CkvdtItEGKgQSJHaJl4EkYBIWjbdDGEAV+BEY4eWv28eIGh5L
EeeO/fMHT8k64KNU8N4i/HeoPU8aPeY5yes3eJ9a0WIap3lOZIzkikqjWIhjcyUK6JETCfTIBZWV
GznSOPlu0bSrs0tL1MGUhPBFt0UZOaobE64ghe1kNpZZTsHCutLEjgX0klB6Ro0+mDQrRhs3rI5t
w7uyT7Heqw3DkMx9YLX0fFJ/OSS9mc6XkqPKCIEubnNEiPtkALffevOQjsM+sIeTqbCTmZepwHNK
VsUqXGqwtbZ0nwDoVNOljt0DRV4r62EAg+VQWpa42KuU5J5HeRJfDvhK3e4lkS5ZGmiQKU30rjDe
HGJg08ZyijwYxHZI97t9Nr9br8Zc7GUiNwrbdfdYgNUKZew0WiNaQVKaqjXjvwgtjzCuvr/DTYN1
EfJWPW2/yRTw+Qk9eEiPp5SHpb2LD7Ys8cKnjX0T58DJnawKWrDBvrirndCPyc4151mNvUvH7ott
jAsAhRFc2l0QyiebsMH8bS/g5G/xV1fcwIUALbQMAnUg8nsV281f6GXUdGZMx8=X02j7
