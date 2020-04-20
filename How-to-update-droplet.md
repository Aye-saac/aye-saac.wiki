## Exporting the built image

1. Create docker image on local machine: `docker-compose build`
1. Make sure it works: using `docker-compose up`
1. Bring it down: `docker-compose down`
1. Get the `NEW_IMAGE_ID` of the _main_ image from `docker images`
1. Export the image `docker save NEW_IMAGE_ID | gzip ayesaac.tar.gz`


## Upload the new image

1. Connect to the droplet via SFTP
1. Make sure you are in the `root/` folder
1. Remove any old `*.tar` files
1. Upload the saved image to `root/`
1. Paste the ID of the image you just uploaded into your local version of `docker-compose.yaml`
1. Wait for the `*.tar.gz` file to finish uploading
1. Replace the `docker-compose.yaml` in the `root/` dir of the droplet
1. Close SFTP connection.

## Replacing the image on the droplet.

1. `ssh` into the droplet with `root@XXX.XXX.XXX.XXX`
1. Run `docker-compose down`
1. Get the `OLD_IMAGE_ID` of the old image from `docker images`
1. Remove the old image using `docker image rm OLD_IMAGE_ID`
1. Load the new image into docker with `docker load -i ayesaac.tar.gz`
1. Run `docker-compose up -d` to start it in the background.
1. Ensure it is working by running a query on it. 