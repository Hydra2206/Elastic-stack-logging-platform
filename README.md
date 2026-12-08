#Created a centralized looggin with Elastic-stack

Tools used:
Fluentbit -> Logstash -> ElasticSearch -> Kibana

Fluentbit is collecting app and container level logs;
Logstash is enriching logs and sending those logs to ElasticSearch;
ElasticSearch is used for indexing and make the searching faster;
Kibana is used for data discovery and creating Dashboard and data visualization;

Steps to cofigure resources inside cluster
1. Install ECK CRDs
2. Install ECK operator
3. StatefulSet for ElastciSearch resource
4. Deployment for Kibana
5. StatefulSet for Logstash
6. Deployed Fluentbit as DaemonSet using Helm
7. Created a log-generator-pod for generating app logs in real time
8. Created an ES ILM policy (log retention policies)
9. Configured an Index template (for index management)
10.Created Kibana dashboards

PS: steps 8 and 9 performed in Kibana Dev tools

########### IMPORTANT CONCEPTS TO UNDERSTAND ############
1) How fluentbit is collecting application logs as inputs & outputs events to logstash using HTTP
2) How Logstash piplines works
3) Index management


