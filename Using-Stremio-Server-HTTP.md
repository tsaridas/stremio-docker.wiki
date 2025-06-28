If you exposed the ports 8080 for HTTP just point your streaming server (http://{LAN IP}:8080/) in settings to the lan ip address and set the server to be http://{LAN IP}:8080/ and enjoy. Make sure you set NO_CORS=1 with this option.

This is the easy option since there is no need to setup and dns or have an external ip. **Do not** set the IPADDRESS env variable if you just want HTTP. You do not need to expose port 11470 or 12470 with this option but you will only be able to use the Webplayer with HTTP.
Alternatively you can also pass AUTO_SERVER_URL=1 to the environmental variables of the container to automatically setup the server. 
<pre>
$ docker run -d \
  --name=stremio-docker \
  -e NO_CORS=1 \
  -e AUTO_SERVER_URL=1 \
  -v ~/.stremio-server:/root/.stremio-server \
  -p 8080:8080/tcp \
  -p 11470:11470/tcp \
  --restart unless-stopped \
  tsaridas/stremio-docker:latest
</pre>
