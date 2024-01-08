Welcome to the grist-omnibus-vvf wiki!

## How to run the container with Podman

```
podman run
  --rm \  remove automatically created volumes
  --detach \  run the container in the background
  --name grist-omnibus \ assign a name to the container
  --volume /var/lib/mongo:/data/db:Z \  Create a bind mount. :Z relabel file objects on the shared volumes for SELinux
  docker.io/library/mongo
```

```
mkdir -p /home/grist/persist
docker run \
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
  -v /home/grist/persist:/persist:Z \ bind local dir to container dir, :Z relabels for SELinux
  --name grist \
  --rm \ remove automatically created volumes
  -i \ interactive
  -t \ allocates a pseudo-tty and attach to the standard input
  ghcr.io/ict-vvf-genova/grist-omnibus-vvf  \ image
```