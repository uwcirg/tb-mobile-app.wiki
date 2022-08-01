# Spin Up Documentation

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
    
    

## Environment Variable Definitions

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

Deploying:

If you run into this error about an existing PID

```
web_1      | => Booting Puma
web_1      | => Rails 6.0.4.4 application starting in production 
web_1      | => Run `rails server --help` for more startup options
web_1      | A server is already running. Check /foundation/tmp/pids/server.pid.
web_1      | Exiting
web_1      | Your RubyGems version (3.0.3) has a bug that prevents `required_ruby_version` from working for Bundler. Any scripts that use `gem install bundler` will break as soon as Bundler drops support for your Ruby version. Please upgrade RubyGems to avoid future breakage and silence this warning by running `gem update --system 3.2.3`
```

Just hard kill the docker container and bring it back up:

```
docker-compose stop web
docker-compose rm web
docker-compose up -d
```