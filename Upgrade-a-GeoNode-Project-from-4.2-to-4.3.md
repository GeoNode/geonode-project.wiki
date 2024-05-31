To upgrade the follownig changes are needed:

 - [src/requirements.txt](https://github.com/GeoNode/geonode-project/blob/4.3.0/src/requirements.txt#L1): set the requirement to `GeoNode==4.3.0`
 - set the value of [GEONODE_BASE_IMAGE_VERSION](https://github.com/GeoNode/geonode-project/blob/4.3.0/.env.sample#L10C1-L10C27) to `4.3.0` inside the `.env.sample` and the generated `.env` files

If you deploy with Docker you will need to rebuild the `Django` image with the command:

```
docker compose build django
``` 

and then restart the service.