1. Make sure you have a .netrc file in your home directory with contents like:
   ```shell
   machine beehub.nl
   login <your_login>
   password <your_password>
   ```

  That way you can use `curl` with the `-n` switch (shorthand version of `--netrc`) to read your credentials from that file.

* You can **upload a file** with cURL:
  ```shell 
  curl -n -T /path/to/file https://beehub.nl/path/to/destination/
  ```

  To display **information about the upload process**, redirect the standard output to a file:
  ```shell 
  curl -n -T /path/to/file \
  https://beehub.nl/path/to/destination/ > /tmp/curl.log
  ```

* To view a **directory listing** with cURL (`NOTE:` what you are doing there is asking for "no property" on every sub-item, which yields a clean list of only the resources' `href`, which is what you need)
  ```shell
  curl -n -H "Depth: 1" -X PROPFIND \
  --data '<D:propfind xmlns:D="DAV:"><D:prop/></D:propfind>' \
  -L https://beehub.nl/path/to/list/
  ```

  To view the resource type of each sub-item (showing a different syntax for `cURL`):
  ```shell
  curl --netrc -i -X PROPFIND \
  https://beehub.nl/path/to/list/ --upload-file - -H "Depth: 1" <<EOF
  <?xml version="1.0"?>
  <a:propfind xmlns:a="DAV:">
  <a:prop><a:resourcetype/></a:prop>
  </a:propfind>
  EOF
  ```