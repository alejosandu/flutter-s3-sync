This project is about a flutter desktop app that sync selected paths on the system to a configured s3 bucket.
The things that can be configured are:
- AWS public and secret keys as main setup

For each path will be:
- The selected path to sync
- The destination bucket to store the files
- The destination folder in case the bucket have it (if not then create it automatically)
- A check that acts as a toggle to enable/disable the sync of the selected path

The interfaces works as a file explorer.
- First will be a list of buckets available.
- The app works as a sync
  - if file dont exist in local then download it
  - if file dont exists in remote then send it
  - if file exists on both then ask if download remote of upload the local (prioritize the upload of the local)

The app can be started manually on the desktop (Compatible with linux, windows and macos)
with the option enable autostart