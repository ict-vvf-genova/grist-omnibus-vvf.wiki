Welcome to the grist-omnibus-vvf wiki!

## How to run the container with Podman

This works:
```
mkdir -p /home/egissi/persist
export PORT80=8080
podman run \
  -p $PORT80:80 \
  -e URL=http://$(hostname -f):$PORT80 \
  -e TEAM=vvf-ge \
  -e EMAIL=owner@vigilfuoco.it \
  -e PASSWORD=topsecret \
  -v /home/egissi/persist:/persist:Z \
  --name grist --rm \
  -it ghcr.io/ict-vvf-genova/grist-omnibus-vvf:main
```

```
mkdir -p /home/egissi/persist
openssl req -newkey rsa:2048 -new -nodes -x509 -days 3650 -keyout key.pem -out cert.pem
podman run \
  -p 80:80 -p 443:443 \
  -e URL=https://$(hostname -f) \
  -e HTTPS=manual \
  -v $(pwd)/key.pem:/custom/grist.key \
  -v $(pwd)/cert.pem:/custom/grist.crt \
  -e TEAM=vvf-ge \
  -e EMAIL=owner@vigilfuoco.it \
  -e PASSWORD=topsecret \
  -v /home/egissi/persist:/persist:Z \
  --name grist --rm \
  -it ghcr.io/ict-vvf-genova/grist-omnibus-vvf:main
```

This does not:
```
mkdir -p /home/grist/persist
podman run \
  -p 80:80 -p 443:443 \ host:container port mapping
  -e URL=https://apps.ge.dippvf.it \ URL at which Grist will be accessed
  -e HTTPS=auto \ mandatory if URL is https protocol. Can be auto (Let's Encrypt), or manual
  -e TEAM=vvf-ge \ a short lowercase identifier
  -e EMAIL=admin@vigilfuoco.it \
  -e PASSWORD=topsecret \
  -e EMAIL2=user1@vigilfuoco.it \
  -e PASSWORD2=topsecret \
  -e EMAIL3=user2@vigilfuoco.it \
  -e PASSWORD3=topsecret \
  -e EMAIL4=user3@vigilfuoco.it \
  -e PASSWORD4=topsecret \
  -e EMAIL5=user4@vigilfuoco.it \
  -e PASSWORD5=topsecret \
  -e EMAIL6=user5@vigilfuoco.it \
  -e PASSWORD6=topsecret \
  -e http_proxy=$http_proxy \
  -e https_proxy=$https_proxy \
  -e no_proxy=$no_proxy \
  -v /home/grist/persist:/persist:Z \ bind local dir to container dir, :Z relabels for SELinux
  --name grist \
  --rm \ remove automatically created volumes
  -i \ interactive
  -t \ allocates a pseudo-tty and attach to the standard input
  ghcr.io/ict-vvf-genova/grist-omnibus-vvf  \ image
```

If providing your own certificate (HTTPS=manual), provide a private key and certificate file as /custom/grist.key and custom/grist.crt respectively:

```
podman run \
  ...
  -e HTTPS=manual \
  -v $(PWD)/key.pem:/custom/grist.key \
  -v $(PWD)/cert.pem:/custom/grist.crt \
  ...
```

You can change dex.yaml (for example, to fill in keys for Google and Microsoft sign-ins, or to remove them) and then either rebuild the image or (easier) make the custom settings available to the omnibus as /custom/dex.yaml:

```
podman run \
  ...
  -v $PWD/dex.yaml:/custom/dex.yaml \
  ...
```

## Proxy?

https://github.com/traefik/traefik/issues/1110

## systemd service for the container

Source: https://www.tutorialworks.com/podman-systemd/

We want to create a systemd service for the container.

```
podman generate systemd \
    --new --name grist \
    > /etc/systemd/system/grist.service
```

Check:
 `$ ls -al /etc/systemd/system/grist.service`

The final step is to enable the service, and start it:

```
$ systemctl enable grist
$ systemctl start grist
```

When the server gets rebooted, systemd will restart the container.
Let’s check it with:

`$ podman ps`

## How to run cron jobs inside a docker container?

Or?