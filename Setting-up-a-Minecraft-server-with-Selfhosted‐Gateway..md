# Setting up a Minecraft server with Selfhosted-Gateway
This is a small step-by-step guide for a common use case for the Selfhosted-Gateway.

First, follow the steps in the README to get the Selfhosted-Gateway of the system up and ready to create links. You can find that [here.](https://github.com/zacharylott94/selfhosted-gateway-dev?tab=readme-ov-file#gateway)

For this tutorial, we will use a [Minecraft server docker container available on github.](https://github.com/itzg/docker-minecraft-server) By default, this container grabs the latest version of Minecraft (version 1.20.4 as of the writing of this tutorial). The docker compose snippet we are after can be found [here.](https://docker-minecraft-server.readthedocs.io/en/latest/#using-docker-compose) Wherever you would like your server data to be persisted at, create a `docker-compose.yml` file there and paste the compose snippet for the Minecraft container there.

![image](https://github.com/zacharylott94/selfhosted-gateway-dev/assets/37595873/4996c6ad-44f8-45b3-b2b6-5d339ce65633)


![image](https://github.com/zacharylott94/selfhosted-gateway-dev/assets/37595873/4a5ab7ee-e9b2-4af4-9409-add99db47e17)

If you `docker compose up -d` at this point in your Minecraft server directory, the server container will be pulled down and instantialized. You can connect to it via localhost to make sure you can get in.

![image](https://github.com/zacharylott94/selfhosted-gateway-dev/assets/37595873/bb173b15-b4f6-44e4-9966-df1557038a18)

![image](https://github.com/zacharylott94/selfhosted-gateway-dev/assets/37595873/8ca6c5ce-f2d3-4dac-bf44-ace383074235)

Now, all we have to do is go to our selfhosted-gateway directory to use a script to generate our link container snippet. The command will look like this: `make link GATEWAY=root@123.456.789.101 FQDN=minecraft.domain.com EXPOSE=TCP://mc:25565`

Be sure to replace your GATEWAY and FQDN variables with your own values.

The output from this command will look something like the snippet below. Copy and paste that into your `docker-compose.yml` that has your minecraft server in it.

```
  link:
    image: fractalnetworks/gateway-client:latest
    environment:
      LINK_DOMAIN: mcshg.jumpingcrab.com
      EXPOSE: mc:25565
      GATEWAY_CLIENT_WG_PRIVKEY: ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒
      GATEWAY_LINK_WG_PUBKEY: ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒
      GATEWAY_ENDPOINT: 5.161.227.21:32843
      # Remove following to disable basic authentication
      BASIC_AUTH: admin:admin
      # Remove following line to get certs from Let's Encrypt
      TLS_INTERNAL: true
      # CADDY_TLS_PROXY: true
      # CADDY_TLS_INSECURE: true
      FORWARD_ONLY: true
      NEW_FORWARDING_BEHAVIOR: true
    restart: unless-stopped
    cap_add:
      - NET_ADMIN
```

If you now `docker compose up -d` again in your minecraft server directory, a new link container should be spun up. You should now be able to connect to your minecraft server from your gateway domain name.

![image](https://github.com/zacharylott94/selfhosted-gateway-dev/assets/37595873/166e1921-648e-4991-9301-a2d978f813f1)

![image](https://github.com/zacharylott94/selfhosted-gateway-dev/assets/37595873/9a6d1725-3a74-4a0b-8b92-ae85a9fb336e)

There we go! Enjoy! Similar steps can be taken to get *any* game server you want up and going. All you need is a docker container with the server software.

