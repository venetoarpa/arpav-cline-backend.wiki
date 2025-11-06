The deployed system's files are located under the `/opt/arpav-cline` directory on the production machine.

The system is orchestrated via a combination of docker compose and systemd, whereby the first ensures 
that all services of the system are correctly stopped/started when the machine reboots and the first
ensures the correct start/stop of the docker daemon itself. 

The docker compose file is located at `/opt/arpav-cline/compose.yaml`.


## Inspecting system services

The system is composed of the following docker services:

- `reverse-proxy` - a traefik instance which serves as a network proxy 
- `frontend` - the frontend javascript application
- `webapp` - the backend python application
- `db` - a postgresql database that stores backend-related state 
- `martin` - a vector tile server
- `prefect-server` - a backend-related component that is responsible for scheduling and triggering periodic tasks
- `prefect-static-worker` - a backend-related component that performs the work of periodically refreshing observation-related data
- `prefect-db` - a postgresql database for the `prefect-server` component
- `tolgee-app` - a frontend-related application that deals with translation of the GUI
- `tolgee-db` - a postgresql database for the `tolgee-app` component

these can be inspected by running docker-related commands:

- `docker ps` - to get an overview of all running services
- `docker inspect arpav-cline-<service-name>-1` - to get details about running containers for each service


## Inspecting log files

Log files can be inspected by either using the `docker logs` command or using `journalctl`. For example, to check the logs of the `webapp` service:

```shell
# either use docker logs
docker logs -f arpav-cline-webapp-1

# or the standard journalctl
journalctl -f CONTAINER_NAME=arpav-cline-webapp-1
```

> [!WARNING]
> #### Modifying log levels
>
> The `webapp` service, which is the main backend service, allows controlling the logging level in order to get more output - **note that this is not recommended**, as it will have an impact on the performance of the system. In order to do so you may:
> 1. Modify the `/opt/arpav-cline/ production-log-config.yml` file replacing `level: INFO` with `level: DEBUG` in the appropriate logger in the `loggers` section
> 2. Stop and then start the stack again, as shown in the following section


## Controlling system operation

In order to stop the system, use the following commands:

```shell
cd /opt/arpav-cline
docker compose -f compose.yaml stop
```

In order to start the system, use the following commands:

```shell
cd /opt/arpav-cline
docker compose -f compose.yaml start
```


## Configuring TLS certificates

Configuration of TLS certificates should be made by:

1. Modifying the system deployment configuration file

    Edit the `opt/arpav-cline/prod-deployment.cfg` file. Look for the `[reverse_proxy]` section and proceed to change the following keys:

    - tls_cert_path - Full path to the `.crt` file that has the TLS certificate to be used (be careful, it needs the `bundle.crt` aka `chained.crt`)
    - tls_cert_key_path - Full path to the `.key` file that has the TLS certificate key

2. Copy (and overwrite) also into the directory `/etc/ssl/private/` the `.key` file that has the TLS certificate key.

3. Redeploying the system. This is a matter of following the procedure shown below in the [subsequent deployments section](#subsequent-deployments).


## Deployment of new versions of the system

Deployment to production environment follows a semi-automated process and requires SSH access

It uses a deployment script, coupled with a suitable configuration file, which takes care of most 
deployment-related tasks. The script is located on the backend repo, at the `/deployments/deploy.py` relative path.


### Overview

Deployments work by using suitable `docker compose` configuration files. The workflow is automated by the deployment 
script and consists of:

1. Retrieving the latest version of the deployment-related files from the source code repository
2. Standing down the docker compose stack, if it is running
3. Updating system docker images by pulling their specified versions from the docker registry
4. Standing up the stack again, with the new images
5. Updating translations and perform any database migrations


### Initial production environment bootstrap

In order to ensure a healthy deployment environment exists we need to perform some bootstrapping steps:

- [Have all necessary system packages installed](#have-all-necessary-system-packages-installed)
- [Ensure there is a periodic cleaning of unused docker images](#ensure-there-is-a-periodic-cleaning-of-unused-docker-images)
- [Login to github docker registry](#login-to-docker-registry)


##### Have all necessary system packages installed

Ensure `git` and `docker` are installed:

```shell

sudo apt-get install --yes \
    curl \
    git
    
curl \
    -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    sudo gpg \
    --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io

sudo groupadd docker
sudo usermod -aG docker $USER
```

If installing docker, be sure to log out of the current session and then log back in, which would be necessary
for the new group memberships to be loaded.

##### Ensure there is a periodic cleaning of unused docker images

The backend source code repository contains sample systemd unit files that can be used to set up a periodic
service which cleans up any unused docker images. These sample files are located at the `/deployments/systemd-unit-files`
path. They consist of two files:

- `clean-docker-images.service` - specifies that the command `docker system prune --all --force` shall be run
- `clean-docker-images.timer` - specifies that the `.service` file shall run every sunday at 01h

Copy both of them on to the node's `/etc/systemd/system` directory. Modify the `.service` file, ensuring that
any `{CHANGE_ME}` placeholder values get modified to their correct value.

Finally, enable the timer by running:

```shell
sudo systemctl start clean-docker-images.timer
```


##### Login to docker registry

The deployment workflow pulls docker images from the `ghcr.io` docker registry. This registry is owned by github and
does not allow anonymous access. Therefore, it is necessary to log in to the registry in order to be able to download
images from it.

Currently, the github registry can only be accessed by registered users and it needs a user to provide either their 
password or a personal access token (PAT).

Obtain a relevant PAT and then login to the registry:

```shell
docker login ghcr.io

# when instructed, provide the user email and PAT
```


### Deployment preparation

In order for a deployment to be possible we need to perform some preparations:

- [Upload docker images to the github docker registry](#upload-docker-images-to-the-github-docker-registry)
- [Create base deployment directory and copy the relevant files over](#create-base-deployment-directory-and-copy-the-relevant-files-over)
- [Create or modify the deployment configuration file](#create-or-modify-the-deployment-configuration-file)


##### Upload docker images to the github docker registry

Deployments to production use docker images and expect to be able to retrieve them from the github docker registry.
Therefore, images for both the backend and the frontend applications must have been previously uploaded to the registry
in order to be deployed.

The deployment script can be told which images to use for backend in frontend by one of two ways:

1. Passing the `--backend-image` and `--frontend-image` parameters when calling the deployment script
2. Having the `main.backend_image` and `main.frontend_image` parameters properly configured in the deployment 
   configuration file

In either case, the value of both the backend and frontend image parameters must be the full URL of the docker image,
including the registry and including the tag name.

> [!NOTE]
> ##### Prefer to deploy versioned docker images
> 
> In order to make it easy to always know which code is running in the production environment, always use a properly
> versioned docker tag. This means pushing a git tag to the respective source code repository and using the same
> name for the docker image tag too.
> Pushing a git tag and building a docker image with the same tag should optimally be done in sequence, by an automated
> project, like a CI pipeline.

Both the backend and frontend source code repositories have Continuous Integration (CI) pipelines running on the github 
actions platform. These CI pipelines will build a new docker image when a new git tag is pushed to the respective source
code repository, tag the built docker image with the same tag used in git, and then push the image to the docker 
registry.


##### Create base deployment directory and copy the relevant files over

The deployment script must be able to operate on some directory as it needs to fetch files from the source code 
repository. Create a suitable directory:

```shell
DEPLOYMENT_ROOT=/opt/arpav-cline
sudo mkdir ${DEPLOYMENT_ROOT}
sudo chown $(id -u):$(id -g) ${DEPLOYMENT_ROOT}
cd ${DEPLOYMENT_ROOT}
```

Now clone the backend source code repository and get the initial version of the deployment files:

> [!NOTE]
> This is a bootstrap procedure that only needs to be done once. Subsequent deployments will re-download
> the necessary files automatically.


```shell
# clone repo and get initial deployment files
git clone https://github.com/geobeyond/Arpav-PPCV-backend.git
cp Arpav-PPCV-backend/deployments/deploy.py .
cp Arpav-PPCV-backend/deployments/sample-prod-deployment.cfg .
rm -rf Arpav-PPCV-backend
```

Although not strictly required, you should also copy into this directory:

- TLS-related files
- traefik basic auth users file
- uvicorn log config file

This is just for keeping everything together


##### Create or modify the deployment configuration file

The deployment configuration file is required for the deployment script to execute properly. This file must be
in a format suitable for parsing with Python's [configparser](https://docs.python.org/3.10/library/configparser.html) 
library. The backend code repository contains a sample configuration file, which can be copied and used as a base. This
sample file is located at `/deployments/sample-prod-deployment.cfg`.

```shell
cd ${DEPLOYMENT_ROOT}
mv sample-prod-deployment.cfg prod-deployment.cfg
```

The file is expected to contain the following entries and all of them are mandatory, with two notable exceptions, 
as mentioned in the previous section:

| section | parameter | description | example |
|-|-|-|-|
| main | backend_image | full docker registry URL of the backend image | ghcr.io/geobeyond/arpav-ppcv-backend/arpav-ppcv-backend:v1.0.0 |
| main | db_image_tag | tag name of the `postgis/postgis` image to use for various DB containers | 16-3.4 |
| main | deployment_root | path to the directory where the deployment files reside | /opt/arpav-cline |
| main | frontend_image | full docker registry URL of the frontend image | ghcr.io/geobeyond/arpav-ppcv/arpav-ppcv:v1.0.0 |
| main | discord_notification_urls | comma-separated list of discord-webhook URLs which will be notified when a deployment is done | |
| main | deployment_files_repo | URL of the git repository where the deployment-related files reside | https://github.com/geobeyond/Arpav-PPCV-backend.git |
| main | martin_image_tag | tag name of the `ghcr.io/maplibre/martin` image to use | v0.13.0 |
| main | prefect_server_image_tag | tag name of the `prefecthq/prefect` image to use | 3.0.0rc17-python3.10 |
| db | name | name of the backend db | arpavppcv |
| db | password | password of the backend db. Choose something hard to guess and keep it secret. |  |
| db | user | username of user that connects to the backend db | arpav |
| prefect_db | name | name of the prefect db | prefect |
| prefect_db | password | password of the prefect db. Choose something hard to guess and keep it secret. |  |
| prefect_db | user | username of user that connects to the prefect db | prefect |
| reverse_proxy | image_tag | tag name of the `traefik` image to use | 3.0.2 |
| reverse_proxy | tls_cert_path | local path to TLS certificate | /opt/arpav-cline/cert.crt |
| reverse_proxy | tls_cert_key_path | local path to TLS certificate key | /opt/arpav-cline/cert.key |
| reverse_proxy | traefik_users_file_path | local path to traefik basicauth users file. This contains users that can access the prefect UI section | /opt/arpav-cline/basicauth-users.txt |
| tolgee_app | env_tolgee_authentication_initial_password | initial password for the tolgee user | |
| tolgee_app | env_tolgee_authentication_jwt_secret | JWT secret key for auth-related tasks | |
| tolgee_app | env_tolgee_frontend_url | public URL of the tolgee service | https://clima-tolgee.arpa.veneto.it |
| tolgee_app | image_tag | tag name of the `tolgee/tolgee` image to use | v3.71.4 |
| tolgee_db | name | name of the tolgee db | tolgee |
| tolgee_db | password | password of the tolgee db. Choose something hard to guess and keep it secret. |  |
| tolgee_db | user | username of user that connects to the tolgee db | tolgee |
| webapp | env_admin_user_password | password for the user that is able to access the admin section | |
| webapp | env_admin_user_username | username for the user that is able to access the admin section | admin |
| webapp | env_cors_origins | comma-separated list of allowed CORS origins | https://clima.arpa.veneto.it |
| webapp | env_num_uvicorn_worker_processes | how many worker processes should the uvicorn server use | 4 |
| webapp | env_public_url | public URL of the system | https://clima.arpa.veneto.it |
| webapp | env_session_secret_key | secret key used in sessions | |
| webapp | env_thredds_server_base_url | base URL of the THREDDS server | https://thredds.arpa.veneto.it/thredds |
| webapp | env_uvicorn_log_config_file | local path to the uvicorn log configuration | /opt/arpav-cline/prod-log-config.yaml |


### Deploy the system

After having gone through the steps mentioned in the previous sections, performing an actual deployment is simple:
just execute the deployment script, passing it the correct configuration file and the `--confirm` flag:

```shell
cd ${DEPLOYMENT_ROOT}
python3 deploy.py --config-file prod-deployment.cfg --confirm
```

### Prepare the application

After deployment you may need to

- bootstrap the application data (if needed - usually only on the first deployment, or if the DB has been recreated)

    ```shell
    docker exec -ti arpav-cline-webapp-1 \
        poetry run arpav_cline bootstrapp all \
            /home/appuser/app/data/spatial-regions \
            /home/appuser/app/data/municipalities-istat-2021.geojson
    ```

- fetch observation station data

    Use the prefect web UI, which is available at the `/prefect/ui` endpoint to schedule a run of the existing deployments, ensuring that they are run sequentially (one after the other) in the following order:

    - `refresh_stations`
    - `refresh_measurements`
    - `refresh_station_variables`

- restart the vector tile server by issuing the following:

    ```shell
    docker compose -f compose.yaml down martin \
        && docker compose -f compose.yaml up -d --force-recreate martin
    ```


### Subsequent deployments

After the first deployment, subsequent deployments to production are simpler:

1. Access the production environment and adjust the contents of the `prod-deployment.cfg` file - this needs at least the versions of the backend and frontend which are to be deployed

2. Run the deployment script:

    ```shell
    python3 deploy.py --config-file prod-deployment.cfg --confirm
    ```

> [!NOTE]
>
> Making new releases of the system backend and/or frontend components is not in scope for the current guide, 
> but in short, in order to be deployable, a new release must be packaged up as a docker image and published in a public docker 
> registry - this is a current software-development practice.
>  
> The `geobeyond/arpav-cline-{backend|frontend}` repositories have some automation in place to automatically build and publish 
> these images. This automation has been turned off for the `venetoarpa/arpav-cline-{backend|frontend}` repositories as it would require some additional configuration of repository secrets in order to work. Setting this up is not a hard task, but is still something which would only be done in the context of new development work on the project.
>
> This is however a type of task that should be made by software developers when performing bug fixing or working on new features.
> This is not something needed in order to manage the operation state of the system.
