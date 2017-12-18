# Cpf Urls

This page contains further explanations regarding the Urls of the cpf service:

1. http://cpf.mydomain.org/cpfs - a RESTful http web API for inclusion and validation of CPF/CNPJ numbers.
2. http://cpf.mydomain.org/status - statistics of the proxy web server.
3. http://cpf.mydomain.org/ - a single page application for acessing /cpfs service.

## Access point: /cpfs

This is a RESTful HTTP service for performing CRUD operations on CPF / CNPJ numbers.

### Data model

Each entry has the following attributes:

* _blacklisted_: boolean, generic
* _comment_: string, generic
* _cpf_: string, CPF or CNPJ number with digits only
* _id_: string, unique entry ID
* _is_cnpj_: boolean, tells if _cpf_ is a CNPJ
* _name_: string, generic

### Access verbs and locations

The following locations and http verbs are recognized:

**GET /cpfs**

Retrieval of all collection in json format.

```
lorandi@cafeina:~$ http -a guest:guest -j GET http://cpf.mydomain.org/cpfs
HTTP/1.1 200 OK
Connection: keep-alive
Content-Length: 463
Content-Type: application/json
Date: Sun, 17 Dec 2017 23:40:33 GMT
Server: nginx/1.13.7

{
    "data": [
        {
            "blacklisted": true,
            "comment": "",
            "cpf": "24603682832",
            "id": "5a3322767de86c00071ac933",
            "is_cnpj": false,
            "name": ""
        },
        {
            "blacklisted": false,
            "comment": "",
            "cpf": "28234170000150",
            "id": "5a33228f7de86c00071ac934",
            "is_cnpj": true,
            "name": ""
        }
    ]
}
```

**GET /cpfs/{id}**

Get an entry by `id` attribute.

**GET /cpfs/by_cpf/{cpf}**

Get an entry by `cpf` attribute.

**POST /cpfs**

Create a new entry. `cpf` attribute must be unique.

**DELETE /cpfs/{id}**

Delete an entry by `id` attribute.

**PUT /cpfs/{id}**

Update an entry by `id` attribute.

## Access point: /status

This Url shows statistics from the web server (nginx service):

Information is retrieved in plain text and has the following format:

```
Active connections: 1 
server accepts handled requests
 20 20 58 
Reading: 0 Writing: 1 Waiting: 0
```

Interpretation of the above values ([source](https://easyengine.io/tutorials/nginx/status-page/)):

* _Active connections_ – Number of all open connections. This doesn’t mean number of users. A single user, for a single pageview can open many concurrent connections to your server.
* _Server accepts handled requests_ – This shows three values:
  1. Total accepted connections.
  2. Total handled connections. Usually first 2 values are same.
  3. Number of handles requests. This is usually greater than second value.
* _Reading_ – nginx reads request header.
* _Writing_ – nginx reads request body, processes request, or writes response to a client.
* _Waiting_ – keep-alive connections, actually it is active – (reading + writing). This value depends on keepalive-timeout.

## Access point: /

This downloads the frontend application to your browser and starts it. The frontend is a single page application that connects to the `/cpfs` Rest service for retrieval and update of values.

![Screenshot of cpf frontend](https://github.com/coolparadox/nw-chlg/raw/master/doc/frontend_screenshot.png)

The frontend allows to read, add, delete, edit, blacklist and search CPFs and CNPJ values, relying in the backend for updates and validation.





