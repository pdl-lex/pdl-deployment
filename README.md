# LexoTerm Digital Infrastructure

Contains configuration and infrastructure setup for [LexoTerm](https://lexoterm.de/) and other
lexicographic tools developed as part of
[Neue Potenziale für die digitale Lexikographie des Deutschen](https://pdl.badw.de/).

The infrastructure is distributed in [Docker][docker] containers managed via
[Dokploy](https://dokploy.com/). Its main components are:

1. A Python [api][api] powered by [FastAPI][fastapi]
2. A lexicographic [research application][frontend] based on TypeScript/React and [Vite][vite]
3. One or more databases holding dictionaries and corpora
4. Importers for converting, validating and storing input data in the databases

## Setup

1. Set up the server according to the [LRZ docs][lrz-docs] (set up users, ssh keys, etc.)
2. Install [Docker][docker]. If you set up a dedicated data partition as per LRZ recommendations,
   make sure to set `data-root` in /etc/docker/daemon.json to the correct location (something like
   /mnt/data/docker). Note that already existing images are not automatically moved to the new
   directory – if you plan to migrate them to the new location, see, e.g., [this post][so-docker]
   on Stackoverflow.
3. Install [Dokploy](https://dokploy.com/). In the UI, remember to move to the web server settings,
   add a custom domain (like `manage.your-domain.de` – cf. [DNS Management](#dns-management)).

## DNS Management

To make services available online, you may want to purchase a custom domain and add subdomains like
`api.your-domain.de`. Although you can also use paths like `your-domain.de/api`, many tools expect
to live at the root and may break things when put into a subpath, so subdomains is generally more
hassle-free.

Custom domains can be purchased by LRZ. They can also set up subdomains or give you access to the
DNS management NameSurfer so you can do it yourself (see the [LRZ docs on DNS management][lrz-dns]).

To add a subdomain in webdns.lrz.de, select your domain in the DNS tab and click *Add CNAME*
in the left sidebar. Put the desired prefix as name (e.g., `api` for `api.lexoterm.de`) and enter
the VM's URL as CNAME alias. Confirm with ok. (It may take a few minutes for the domain to become
active.)

## Adding Services

Before you can add services, create a new project in the Dokploy GUI if you haven't done so yet.

There are different options to add services in the Dokploy UI, depending on what kind of service
you'd like to set up. The preferred way seems to be adding services as applications (options 1 and
2 below) because that gives you the most features. In general, however, the procedure is mostly the
same: Create a new service, set up environment variables and the domain, and deploy.

A note on networks: Dokploy services automatically join the dokploy-network so they can talk to
each other by default.

### 1. Adding Published Images

Many of our services are pushed to GitHub Container Registry (GHCR) via CI/CD. Although Dokploy can
also build images (see below), pulling built images from GHCR is preferred because building can put
significant load on the server.

Since you need credentials but don't want to use your actual password here, you should set up a
[Github personal access token][pat] (PAT).

1. In your Dokploy project, click on *Create Service*, select *Application* and pick a name.
2. In the *General* tab, select Docker as provider. In the *Docker Image* field, paste your GHCR url
   (something like `ghcr.io/pdl-lex/your-repo-name/latest`). Use `ghcr.io` as registry url. Username
   is your GitHub username. For the password, paste your personal access token.
   **Do NOT use your personal password.** Click Save.
3. In the *Environment* tab, paste the contents of your .env. Make sure to name the variables
   *exactly* as they are required by the app – since we do not have an editable compose file
   here, we cannot rename variables (like `DATABASE_URL=${MONGODB_URI}`). Click Save.
4. In the *Domains* tab, click *Add Domain*. For the host, use your custom subdomain like
   `my-service.lexoterm.de` (cf. [DNS Management](#dns-management)). Configure the container port
   according to your application (mostly 3000 or 80 – check the Dockerfile in the source repo of the
   service). Enable HTTPS and select Let's Encrypt as certificate provider.
5. If you need volumes, you can add them in the *Advanced* tab. **Important:** If you need to add
   an existing volume, select volume mount and be sure to use the exact name of the volume – it may
   contain a prefix if it was added via Docker compose. To find your volume, ssh into the server and
   run `docker volume ls`. Another caveat: Do not add compose-style file permissions (`:ro`) since
   they are interpreted as part of the path.
6. Back in the *General* tab, click *Deploy*. Wait for the build to finish and the certificate to
   be rolled out (this may take a moment).

If the build fails, check the build log in the *Deployment* tab for errors. If the build goes
through but the app doesn't work, check the container logs for errors: In Dokploy, navigate to the
Docker tab, find your service, click on the three dots and view logs.

### 2. GitHub Repositories containing a Dockerfile

Instead of pulling pre-built images, Dokploy can also build Docker images from dockerfiles. Since
this means that the server takes the hit of building the image (which can be significant depending
on the service), this option is dispreferred.

The overall procedure is very similar to adding published images. For example, to build a Dockerfile
from a GitHub repository that's within our pdl-lex organization:

1. Create a new application service
2. Select GitHub as your provider, LexoTerm-Dokploy as account and the target repository. Click
   save.
3. Pick Dockerfile for the build type. You may set a path if the file is not in the standard
   location. Click save.

The rest is identical to the published image workflow above: Set environment variables, a domain
and volumes as needed and deploy.

### 3. Raw Compose

To migrate services from a docker compose file or for quick testing, Dokploy allows us to build
services by pasting a configuration into the UI. To do so, create a new service and select *Compose*
as type. You can paste your docker compose config starting with `services:`, set environment
variables etc. and deploy. Compose-type services come with a number of trade-offs; they lack some
options available to regular applications, e.g., there is no easy way to set basic authentication or
www-redirection, and pasting configuration into a web GUI is notoriously error-prone (no proper
editor, no version control). Therefore, this should not be used for anything of importance.

## Middlewares

Traefik middlewares can be used to set up, e.g., redirecting, basic authentication, IP whitelisting
and rate limiting.

### Redirecting

Set redirecting (e.g. www to non-www and vice versa) in the *Advanced* tab of application-type
services.

### Basic authentication

Set in the *Advanced* tab of application-type services.

### IP(-range)-based whitelisting

The Dokploy UI and our CMS are only accessible from within LRZ VPN (full tunnel), except for the CMS
content shown on the public website (see [below](#public-cms-content)). This is achieved via a custom
middleware. In the Dokploy UI, open the *Traefik File System*, find middlewares.yml in
the dynamic/ folder and unlock it. Add the following middleware. To find out the correct ip ranges,
ssh into the VM, run `sudo ufw status` and look for the entries marked with `# BADW VPN-Netze`.

```yml
http:
  middlewares:
    # ... other middlewares ...
    restrict-access-to-badw-vpn:
      ipAllowList:
        sourceRange:
          - "..."
          - "..."
          - "..."
          - "..."
```

To apply the middleware to regular services like the CMS, navigate to the *Domains* tab of the
service and edit the domain(s) by adding `restrict-access-to-badw-vpn` to the list of middlewares.

To apply it to the Dokploy interface itself, ssh into the VM, open
/etc/dokploy/traefik/dynamic/dokploy.yml and add the middleware to the `dokploy-router-app-secure`
section:

```yml
dokploy-router-app-secure:
  # ... other stuff ...
  middlewares:
    - restrict-access-to-badw-vpn
```

After saving, the change takes effect immediately.

(You may also edit the file from the Dokploy UI, but there's a risk to mess up the configuration
and lose access to the interface.)

#### Public CMS content

The public website loads its content from the CMS API in the visitor's browser, so these endpoints
must be reachable without VPN. A separate router with a higher priority allows read access to them.
Everything else on the CMS domain, including the login, falls through to the VPN-only router.

To set it up, create /etc/dokploy/traefik/dynamic/cms-public.yml via ssh:

```yml
http:
  routers:
    cms-public:
      rule: >-
        Host(`cms.lexoterm.de`)
        && (Method(`GET`) || Method(`HEAD`) || Method(`OPTIONS`))
        && (Path(`/robots.txt`)
        || PathRegexp(`^/api/(pages|tools|resources|tags|media|globals/footer|globals/settings)(/|$)`))
      priority: 1000
      entryPoints:
        - websecure
      service: CMS_SERVICE_NAME
      tls:
        certResolver: letsencrypt
```

Replace `CMS_SERVICE_NAME` with the name after `service:` in the CMS's own file in the dynamic/
folder. Create this file before adding the middleware to the CMS domain, otherwise the website can't
load its content in the meantime.

Update the file when:

- the website needs a new collection or global: add it to the rule, otherwise it only loads within
  VPN.
- the CMS domain is recreated in Dokploy: the service name may have changed.

To check the setup, disconnect from VPN: <https://cms.lexoterm.de/admin> and
<https://cms.lexoterm.de/api/users/me> should be forbidden, and <https://lexoterm.de/tools> should
load with images.

### Rate limiting

To add rate limiting, e.g., to the api, open the *Traefik File System* in the Dokploy UI, find
middlewares.yml in the dynamic/ folder and unlock it. Add the following middleware (adjust limits
as needed):

```yml
http:
  middlewares:
    # ... other middlewares ...
    fastapi-ratelimit:
      rateLimit:
        average: 300
        burst: 100
        period: 1m
```

The limit applies per IP address. Users in the same network may share one address, so don't set it
too low.

Navigate to the fastapi service, open the *Domains* tab and add `fastapi-ratelimit` to the list of
middlewares.

[docker]: https://www.docker.com/
[api]: https://github.com/pdl-lex/pdl-api
[fastapi]: https://fastapi.tiangolo.com/
[frontend]: https://github.com/pdl-lex/pdl-platform
[vite]: https://vite.dev/
[lrz-docs]: https://doku.lrz.de/faqs-zu-virtuellen-maschinen-am-lrz-10745762.html
[so-docker]: https://stackoverflow.com/questions/59345566/move-docker-volume-to-different-partition
[lrz-dns]: https://doku.lrz.de/dns-service-10333170.html#DNSService-Webdns-EinträgeinLRZ-NameserverüberWebinterface
[pat]: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
