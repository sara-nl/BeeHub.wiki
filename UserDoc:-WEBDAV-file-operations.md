1. Make sure you have a .netrc file in your home directory with contents like:
   ```shell
   machine beehub.nl
   login <your_login>
   password <your_password>
   ```

  That way you can use `curl` with the `-n` switch to read your credentials from that file.

* You can **upload a file** with cURL:

  ```shell 
  curl -n -T /path/to/file https://beehub.nl/path/to/destination
  ```