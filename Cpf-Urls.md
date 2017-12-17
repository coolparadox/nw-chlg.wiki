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


The following locations and http verbs are recognized:

### GET /cpfs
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
            "comment": "Rafael would be a great team member for Neoway!",
            "cpf": "24603682832",
            "id": "5a3322767de86c00071ac933",
            "is_cnpj": false,
            "name": ""
        },
        {
            "blacklisted": false,
            "comment": "Lets hire Rafael",
            "cpf": "28234170000150",
            "id": "5a33228f7de86c00071ac934",
            "is_cnpj": true,
            "name": ""
        },
        {
            "blacklisted": false,
            "comment": "Rafael, this is the right guy for us",
            "cpf": "02259449956",
            "id": "5a36ef5b07d3e500087a47b5",
            "is_cnpj": false,
            "name": "Rafael Lorandi"
        }
    ]
}
```
