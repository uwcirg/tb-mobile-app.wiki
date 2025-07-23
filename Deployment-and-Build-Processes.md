# Deployment Notes

The project is composed of 6 services defined in the ```docker-compose.yml``` file on the backend repo ```tb-foudation```.

bucket
client
redis
web
sidekiq
db


**Service name**|**Description**
-----|-----
bucket|Minio File Server
client|React build served by Apache
redis|Redis object database
web|Rails API
sidekiq|Rails Background Worker
db|Postgres Database

## Spin Up Documentation

1. Clone `uwcirg/tb-foundation` code into the relevant folder on the CIRG servers filesystem
    1. Ask a CIRG team member ( Ivan or John ) about how the filesystem on the server works
    2. The folder will be based on the TLD (ie. `/srv/www/samocare.id` )
2. Create a .env file with all of necessary environment variables declared
    1. TODO: document these in a table somewhere 
    2. Ensure that the ports are matched up to the ones that the CIRG team has defined for their TLD mappings in the Apache configuration
3. Spin up the Docker Compose instance
    1. `docker-compose pull` ( updates to the latest images )
    2. `docker-compose up -d` ( attempts to spin up the containers )
4. Initialize the Rails application
    1. `docker-compose exec web bash -c "bundle exec rails db:create”` ( creates database )
    2. `docker-compose exec web bash -c "bundle exec rails db:schema:load”`  ( creates tables needed for the application )
5. Add accounts that are needed for your deployment
    

<!---
https://jakebathman.github.io/Markdown-Table-Generator/
---> 

## Environment Variable Definitions

Example .env file using these definitions can be found here: [.sample.env](https://github.com/uwcirg/tb-foundation/blob/develop/.sample.env)

**Variable**|**System Component**|**Explanation**|**Example Value:**|**Possible Values**
-----|-----|-----|-----|-----
DEFAULT\_LOCALE|Shared|Sets the default language for text translations in the frontend, and for notification translations on the backend|id|[en,es-Ar,id]
COMPOSE\_FILE|Docker-Compose|https://docs.docker.com/compose/reference/envvars/#compose\_file| | 
API\_DOCKER\_TAG|Docker-Compose|Tag of the image that you want to use for this deployment. Allows you to use images build from specific named branches.|develop|Images listed here https://hub.docker.com/repository/docker/uwcirg/tb-foundation
PORT\_CLIENT|Docker-Compose|System port to expose client container to|3000| 
PORT\_API|Docker-Compose|System port to expose Rails API container to|3001| 
PORT\_MINIO|Docker-Compose|System port to expose Minio to|3002| 
PORT\_REDIS|Docker-Compose|Internal port for Redis|3003| 
URL\_API|Docker-Compose|Final base url for API|https://api.domain.com| 
URL\_CLIENT|Docker-Compose|Final base url for Client|https://domcain.com| 
REDCAP\_EOT\_SURVEY\_LINK|Front End|Link to end of trial survey| | 
MANIFEST\_NAME|Front End|Name to display in app manifest. This is modified in the entrypoint for the client container| | 
MANIFEST\_ICONS\_FOLDER|Front End|Path to a folder in the public folder that contains icons used when installing a PWA on a users device home-screen. Set at container up time, outside of the React build process|/logos/id|[/logos/id,/logos/ar]
HTML\_APP\_TITLE|Front End|Set the HTML title tag at container up time, outside of the React build process| | 
INDONESIA\_PILOT\_FLAG|Front End|Used to filter out certain features that are only available in Spanish, or enable features only used by the Papua study| | 
POSTGRES\_PASSWORD|Back End| | | 
ENVIRONMENT|Back End| | | 
MINIO\_ACCESS\_KEY|Back End| | | 
MINIO\_SECRET\_KEY|Back End| | | 
RAILS\_BASE\_PASS|Back End| | | 
VAPID\_PUBLIC\_KEY|Back End| | | 
VAPID\_PRIVATE\_KEY|Back End| | | 
DEPLOY\_TIME\_ZONE|Back End| | | 
CORS\_ORIGINS|Back End| | | 
SECRET\_KEY\_BASE|Back End| | | 


# Docker Build Process

The React app has been dockerized to make deployment work more easily with ```docker-compose```. Here is an [article](https://medium.com/@shakyShane/lets-talk-about-docker-artifacts-27454560384f) that explains why we use a multi-stage build, please note that this project uses Apache instead of Nginx so the Dockerfile is a bit different. 

Some additions have been made to this process to add dynamic environment variables that depend on the docker-compose env of the deployment. This makes it possible to have multiple deployments with different settings without baking those variables into the image at build time.

### Visual Explanation ( In progress need to update )

<img width="4752" alt="Environment Documentation" src="https://user-images.githubusercontent.com/10137989/182255289-fce18691-cd0f-48a6-9a03-ad9e7dc0ec44.png">

### Stage One: Node Container

* ```yarn build``` is run in the dockerfile
* Some env variables are baked into the build
	* REACT\_APP\_BUILD\_NUMBER
	* REACT\_APP\_GITHUB\_VERSION


These are used to show a meaningful version within the app that is linked to git commit and tags
Files output to /build folder

### Stage Two: Apache Container

* Files from stage one /build are copied into the default apache folder for serving
* When the container is spun up ( ie. ```docker-compose up client``` ) the entrypoint command allows you to run scripts before the container goes up. 

See also: https://github.com/uwcirg/tb-mobile-app/wiki/Hosting---infrastructure-details,-from-CIRG's-puppet-system 
