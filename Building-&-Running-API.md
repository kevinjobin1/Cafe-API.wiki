# How to Build & Run API

To start server, you can build and run the server (CafeServer) in your IDE. 

## Maven
To build and run using Maven :

```bash
mvn clean install
mvn exec:java -pl cafe-api
```
## Docker

To build and run using Docker :

```bash
docker build -t application-glo4002 .
docker run -p 8181:8181 application-glo4002
```

## For Devs
### Workflows 

In this project, we are using a CI Pipeline using Maven with Java.

For more information, see: 

https://docs.github.com/en/actions/using-workflows/about-workflows
