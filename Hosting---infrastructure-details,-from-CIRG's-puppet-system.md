UW CIRG's puppet file for the server that hosted this, a reference for potential future deployments by others:

```
---
classes:
  - role::docker_server

# Monitoring

scaling_docker_breaks_sysstat: true

icinga_vars:
  docker_server: 'true'
  kvm_server: 'intortus'
  http_vhosts:
    "%{::networking.fqdn}":
      http_uri: '/'
  https_vhosts:
    "%{::networking.fqdn}":
      http_uri: '/'


# Common Apache2 Hiera Templates

docroot: &docroot
  docroot: "/srv/www/%{::networking.fqdn}"
  manage_docroot: true
  docroot_mode: '2775'
  docroot_owner: 'root'
  docroot_group: 'dusers'

no_docroot: &no_docroot
  docroot: false
  manage_docroot: false

servername: &servername
  servername: "%{::networking.fqdn}"

filter_logs: &filter_logs
  access_log_env_var: '!dontlog'

common_http: &common_http
  <<: *servername
  <<: *filter_logs
  port: 80
  rewrites:
    - comment: 'Allow metricbeat server-status, Lets Encrypt ACME Challenges'
      rewrite_cond:
        - '%%{}{REQUEST_URI} !^/server\-status'
        - '%%{}{REQUEST_URI} !^/\.well\-known/acme\-challenge/'
      rewrite_rule:
        - '(.*) https://%%{}{HTTP_HOST}%%{}{REQUEST_URI} [R=301,L]'

security_suspension: &security_suspension
  docroot: '/var/www/html'
  rewrites:
    - comment: 'Security Suspension'
      rewrite_cond:
        - '%%{}{REQUEST_URI} !^/maintenance.html'
      rewrite_rule:
        - '(.*) https://%%{}{HTTP_HOST}/maintenance.html [R=301,L]'

common_https: &common_https
  <<: *servername
  <<: *filter_logs
  port: 443
  ssl: true
  ssl_stapling: true
  headers:
    - 'add Strict-Transport-Security "max-age=15768000"'

apache2_based_vhost: &apache2_based_vhost
  <<: *docroot
  <<: *common_http

apache2_based_tls_vhost: &apache2_based_tls_vhost
  <<: *docroot
  <<: *common_https

dhair2_required_settings: &dhair2_required_settings
  override:
    - 'All'
  options:
    - 'Indexes'
    - 'FollowSymLinks'

proxy_headers: &proxy_headers
  proxy_preserve_host: true
  request_headers:
    - 'set X-Forwarded-Proto "https"'
    - 'set X-Forwarded-Port  "443"'

proxy_pass: &proxy_pass
  proxy_pass:
    path: /
    url: http://127.0.0.1:8080/

docker_based_tls_host: &docker_based_tls_host
  <<: *common_https
  <<: *no_docroot
  <<: *proxy_headers
  <<: *proxy_pass

# Deploy VHosts

apache::vhost:
  "%{::networking.fqdn}":
    <<: *apache2_based_vhost

  # Docker cadvisor uses networking.fqdn by default
  #
  #  "ssl-%{::networking.fqdn}":
  #     see profile::docker_server::cadvisor::ssl_frontend

  # Kyle Goodwin PoC for tb-dev

  'kjgood1-dev.cirg.washington.edu':
    <<: *apache2_based_vhost
    servername: 'kjgood1-dev.cirg.washington.edu'
    docroot: '/srv/www/kjgood1-dev.cirg.washington.edu'

  'ssl-kjgood1-dev.cirg.washington.edu':
    <<: *docker_based_tls_host
    servername: 'kjgood1-dev.cirg.washington.edu'
    mdomain: 'kjgood1-dev.cirg.washington.edu'
    proxy_pass:
      path: /
      url: http://127.0.0.1:8400/

  ## TB app testing
  # API

  'tb-api-test.cirg.washington.edu':
    <<: *apache2_based_vhost
    servername: 'tb-api-test.cirg.washington.edu'
    docroot: '/srv/www/tb-api-test.cirg.washington.edu'

  # tb-foundation_web_1
  'ssl-tb-api-test.cirg.washington.edu':
    <<: *docker_based_tls_host
    servername: 'tb-api-test.cirg.washington.edu'
    mdomain: 'tb-api-test.cirg.washington.edu'
    proxy_pass:
      path: /
      url: http://127.0.0.1:8401/

  # Mobile front-end

  'tb-app-test.cirg.washington.edu':
    <<: *apache2_based_vhost
    servername: 'tb-app-test.cirg.washington.edu'
    docroot: '/srv/www/tb-app-test.cirg.washington.edu'

  # tb-foundation_client_1
  'ssl-tb-app-test.cirg.washington.edu':
    <<: *docker_based_tls_host
    servername: 'tb-app-test.cirg.washington.edu'
    mdomain: 'tb-app-test.cirg.washington.edu'
    proxy_pass:
      path: /
      url: http://127.0.0.1:8502/

  # File bucket

  'tb-files-test.cirg.washington.edu':
    <<: *apache2_based_vhost
    servername: 'tb-files-test.cirg.washington.edu'
    docroot: '/srv/www/tb-files-test.cirg.washington.edu'

  # tb-foundation_bucket_1
  'ssl-tb-files-test.cirg.washington.edu':
    <<: *docker_based_tls_host
    servername: 'tb-files-test.cirg.washington.edu'
    mdomain: 'tb-files-test.cirg.washington.edu'
    proxy_pass:
      path: /
      url: http://127.0.0.1:8503/


cron::job:
  deploy-tb-api:
    description: Run TB API deploy script every 20 minutes
    minute: '*/20'
    hour: '*'
    date: '*'
    month: '*'
    weekday: '*'
    user: 'root'
    command:
      systemd-cat --identifier=deploy-tb-api
      /srv/www/tb-api-test.cirg.washington.edu/tb-foundation/bin/deploy_with_migrations.sh
    environment:
      - 'MAILTO=root'
      - 'PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"'
```
(data/nodes/iron.cirg.washington.edu.yaml)