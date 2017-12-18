# Architecture of the Cpf software

This software relies strongly in microservices supported by Docker containers. The following microservices are part of the solution:

* [nginx](https://hub.docker.com/_/nginx/): an open source reverse proxy server for HTTP, HTTPS and other protocols.
* [nginx-gen](https://hub.docker.com/r/jwilder/docker-gen/): a file generator that renders templates using docker container meta-data.
* [letsencrypt-nginx-proxy-companion](https://hub.docker.com/r/jrcs/letsencrypt-nginx-proxy-companion/): a lightweight companion container for the nginx-proxy. It allows the creation/renewal of Let's Encrypt certificates automatically.
* [api](https://github.com/coolparadox/nw-chlg/tree/master/api): handler of `/cpfs` http entry point. Offers a RESTful API for management of CPF / CNPJ values.
* [mongo-db](https://hub.docker.com/_/mongo/): a cross-platform document-oriented database.
* [frontend](https://github.com/coolparadox/nw-chlg/tree/master/frontend): a single page application based in [flux-todomvc](https://github.com/facebook/flux/tree/master/examples/flux-todomvc/) that offers graphical access to `/cpfs` rest service.

## Microservices Diagram

![microservices diagram](https://raw.githubusercontent.com/coolparadox/nw-chlg/master/doc/services.gv.png)