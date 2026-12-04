# Test virus scanning endpoint

This is a compose setup to test virus scanning.

## Run

Setup:

```shell
./test-files/generate-test-files.sh
```

```shell
# change this to the virus scanning endpoint
URL=https://httpbin.org/anything

docker compose run --rm python-http-client ./concurrent-requests.py --url $URL --concurrency 3 --requests 10 --file test-files/medium-archive-with-eicar.zip
```

To send the file as `multipart/form-data` instead of a raw request body, add `--multipart`
(or `-m`). With this flag only multipart requests are performed:
