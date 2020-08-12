JLab uses an intercepting TLS proxy server, and our self-signed PKI certificate must be provided or else the Gradle build will fail to download plugins:

```
docker build -t epics2web. --build-arg CUSTOM_CRT_URL=http://pki.jlab.org/JLabCA.crt
```