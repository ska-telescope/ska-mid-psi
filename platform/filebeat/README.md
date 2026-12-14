# Filebeat

Filebeat is a tool that collects, parses, and forwards log data from servers and/or containers to a centralized destination. At the Mid PSI, it runs inside a docker container on each of the Mid PSI nodes (rmdskadevdu011, rmdskadevdu012, rmdskadevdu013, rmdskadevdu014). 

```
$ docker ps | grep filebeat
7f1630df05dd   elastic/filebeat:9.5.7   "/usr/bin/tini -- /u…"   About an hour ago   Up About an hour             filebeat
```

The log data are forwarded to Elasticsearch which has been deployed to the `hw-management` namespace.

```
$ kubectl get pods,svc,pvc -n hw-management | grep elastic
NAME                                             READY   STATUS      RESTARTS        AGE
pod/mid-cbf-hw-elastic-0                         1/1     Running     0               17d
pod/mid-cbf-hw-elastic-filebeat-setup-66-ns82v   0/1     Completed   0               18d
pod/mid-cbf-hw-elastic-filebeat-setup-73-z692w   0/1     Completed   0               14d
pod/mid-cbf-hw-elastic-filebeat-setup-74-9l2hw   0/1     Completed   0               6d
pod/mid-cbf-hw-elastic-kibana-54765fc479-bmqlb   1/1     Running     0               2d14h

NAME                                TYPE           CLUSTER-IP       EXTERNAL-IP       PORT(S)                                         AGE
service/mid-cbf-hw-elastic          LoadBalancer   10.108.171.180   192.168.128.32    9200:30270/TCP                                  52d
service/mid-cbf-hw-elastic-kibana   ClusterIP      10.100.234.252   <none>            5601/TCP                                        52d

NAME                                                     STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/data-mid-cbf-hw-elastic-0          Bound    pvc-f787b95c-994f-45ec-ae21-3ccf879fa2eb   2000Gi     RWO            bds1           <unset>                 18d
```

## Steps for Updating Filebeat

On each of the Mid PSI nodes, execute the following steps.

1. Stop and remove the existing version of filebeat:
```
docker stop filebeat && docker rm filebeat
```

2. (Optional) If there are significant changes between filebeat versions, it is a good idea to backup the existing filebeat.yml config file.
```
sudo cp -p /etc/filebeat.yml /etc/filebeat.v<old-version>.yml
```

3. Download the desired version of filebeat, for example version 9.5.7:
``` 
docker pull docker.io/elastic/filebeat:9.5.7
```

4. Confirm that the downloaded version of filebeat is running:
```
docker ps | grep filebeat
49d5eb3ffb2b   elastic/filebeat:9.5.7   "/usr/bin/tini -- /u…"   About an hour ago   Up About an hour             filebeat
```

5. Start a new filebeat docker container:
```
docker run -d --name filebeat \
--restart unless-stopped \
--network host \
--user root \
-v /etc/filebeat.yml:/usr/share/filebeat/filebeat.yml:ro \
-v /etc/filebeat-ilm-policy.json:/etc/filebeat-ilm-policy.json:ro \
-v /var/lib/filebeat:/usr/share/filebeat/data \
-v /opt/kube-files/admin.conf:/kube_config:ro \
-v /var/log:/var/log:ro \
-v /var/run/docker.sock:/var/run/docker.sock:ro \
-v /var/lib/docker/containers:/var/lib/docker/containers:ro \
-v /var/lib/containers/storage:/var/lib/containers/storage:ro \
-v /var/run/podman:/var/run/podman:ro \
elastic/filebeat:9.5.7 \
filebeat -e --strict.perms=false
```

6. Verify filebeat version and that filebeat is running without any errors:
```
docker exec filebeat filebeat version
docker logs filebeat
```

## Troubleshooting Common Issues 

1. Elastic Search was updated and the role for cluster access was removed, in which case the filebeat logs will indicate something like this:
```
{"log.level":"error","@timestamp":"2026-12-10T21:33:41.444Z","log.logger":"publisher_pipeline_output","log.origin":{"function":"github.com/elastic/beats/v7/libbeat/publisher/pipeline.(*netClientWorker).run","file.name":"pipeline/client_worker.go","file.line":149},"message":"Failed to connect to backoff(elasticsearch(http://192.168.128.32:9200)): Connection marked as failed because the onConnect callback failed: error loading template: failed to load template: couldn't load template: 403 Forbidden: {\"error\":{\"root_cause\":[{\"type\":\"security_exception\",\"reason\":\"action [indices:admin/index_template/put] is unauthorized for user [filebeat_writer] with effective roles [filebeat_writer], this action is granted by the cluster privileges [manage_index_templates,manage,all]\"}],\"type\":\"security_exception\",\"reason\":\"action [indices:admin/index_template/put] is unauthorized for user [filebeat_writer] with effective roles [filebeat_writer], this action is granted by the cluster privileges [manage_index_templates,manage,all]\"},\"status\":403}. Response body: {\"error\":{\"root_cause\":[{\"type\":\"security_exception\",\"reason\":\"action [indices:admin/index_template/put] is unauthorized for user [filebeat_writer] with effective roles [filebeat_writer], this action is granted by the cluster privileges [manage_index_templates,manage,all]\"}],\"type\":\"security_exception\",\"reason\":\"action [indices:admin/index_template/put] is unauthorized for user [filebeat_writer] with effective roles [filebeat_writer], this action is granted by the cluster privileges [manage_index_templates,manage,all]\"},\"status\":403}","service.name":"filebeat","ecs.version":"1.6.0"}
```

To resolve, on the Mid PSI head node (rmdskadevdu011), create the `filebeat_full` role for elastic search as follows and save it somewhere and set that to the `FILEBEAT_FULL_ROLE` environmental variable (for example `/opt/baremetal-private/elastic/filebeat_full_role.json`):
```
{
  "cluster": [],
  "indices": [
    {
      "names": [ "filebeat-*" ],
      "privileges": [ "write", "create_index", "manage", "manage_ilm", "manage_pipeline", "read" ],
      "allow_restricted_indices": false
    }
  ],
  "run_as": [],
  "applications": [],
  "metadata": {
    "description": "Full write / manage rights for Filebeat indices, pipelines and ILM policies"
  },
  "transient_metadata": {}
}
```

And upload the role to elastic search:
```
curl -u elastic:${ELASTIC_PWD} -XPUT -H "Content-Type: application/json" \
     ${ELASTIC_HOST}/_security/role/filebeat_full \
     -d @${FILEBEAT_FULL_ROLE}
```

where
-  see https://gitlab.com/ska-telescope/sdi/ska-mid-cbf-fhs-baremetal/-/tree/psi-development/platform/charts/fhs-platform?ref_type=heads on how to retrieve the `ELASTIC_PWD`. 
-  and `ELASTIC_HOST` is `http://<elastic service external IP>:9200`

2. The filebeat.yml config file specifies a pipeline template file, `ska_log_parsing_pipeline` that it expects Elastic search to be aware of. This template file comes from:
https://gitlab.com/ska-telescope/sdi/ska-ser-ansible-collections/-/blob/main/ansible_collections/ska_collections/logging/roles/stack/templates/ska_log_parsing_pipeline.json.j2.

The file ends in .j2, but it is a plain JSON with no template variables, so it can be used as is.

This template looks for these fields:
- message, log and ska_message: it parses these with grok/json/kv and redacts secrets in them (password, token, api_key and similar patterns).
- container.labels: it redacts GitLab user metadata (GITLAB_USER_*) here.

It can be updated from time to time, so if the version being used in the Mid PSI is out of date, retrieve it from the main branch of the URL provided above, save it to a temporary location, and follow the steps below to inject it into elastic search.

On the Mid PSI head node (rmdskadevdu011):

```
PIPELINE="ska_log_parsing_pipeline"
PIPELINE_FILE="/opt/baremetal-private/elastic/ska_log_parsing_pipeline.json"

curl -u elastic:${ELASTIC_PWD} -XPUT -H "Content-Type: application/json" \
     http://${ELASTIC_HOST}/_ingest/pipeline/${PIPELINE} \
     -d @${PIPELINE_FILE}
```

Once the updated `PIPELINE_FILE` is injected into elastic search, the filebeat containers on each of the Mid PSI nodes must be stopped, removed, and recreated. Execute steps 1 and 5 from the Steps for Updating Filebeat above on each of the nodes.
