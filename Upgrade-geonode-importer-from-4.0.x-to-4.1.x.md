To successfully upgrade the geonode-importer to 4.1.x version the following action are needed
delete rabbitmq queue
update geonode settings

#### Delete queue via UI
1) Login in the rabbitmq UI 
1) click on the queue tab
1) enter each queue that starts with `importer`
1) scroll down and click on "delete queue"

**NOTE**: the management plugin must be enabled, read the [rabbitmq documentation](https://www.rabbitmq.com/management.html)

![delete_queue](https://github.com/GeoNode/geonode-project/assets/51856725/d4840f2f-7898-4028-b87b-6eed179c2b50)

#### Delte queue via CLI
You can remove the queues using the command rabbitmqctl purge_queue queue_name, using the queue names declared in the geonode settings (all the importer.* queues). If you are running GeoNode in a containerized environment, as an alternative you may remove the whole rabbitmq docker volume so that it will be recreated at the next restart.

## Update Geonode settings

Update the geonode settings with the one available at [this link](https://github.com/GeoNode/geonode-importer/tree/master#configuration)