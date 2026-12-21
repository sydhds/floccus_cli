# Floccus cli development

## Get a xbel file from floccus extension

```
mkdir ./floccus-fixtures

# Start a temporary webdav server
podman run --rm -it \
  --name floccus-webdav \
  -p 8080:8080 \
  -v "$(pwd)/floccus-fixtures:/data:Z" \
  -e RCLONE_USER=testuser \
  -e RCLONE_PASS=testpass \
  docker.io/rclone/rclone:latest serve webdav /data --addr :8080

# Start browser (chrome, brave, chromium...) with fresh profile
brave --user-data-dir=/tmp/floccus-profile --no-first-run
# or Firefox
firefox --profile /tmp/floccus-profile --no-remote

# Bookmarks some url

# Install the Floccus bookmarks sync extension from the Chrome Web Store or Firefox Add-ons.

# Configure Floccus
# New Profile -> Advanced -> WebDAV share
# WebDAV URL: http://__IP__:8080, Username: testuser, Password: testpass
# Bookmarks file: bookmarks.xbel
# Bookmarks folder: /

# Wait a bit or click on "Sync now" button
cp -v ./floccus-fixtures __REPO__/resources/bookmarks.xbel 

```