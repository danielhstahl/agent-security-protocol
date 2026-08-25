# Example of a Level 1

From https://pi.dev/docs/latest/containerization

```sh
docker build -t pi-sandbox -f Dockerfile .

# mac only
socat TCP-LISTEN:9000,fork TCP:$LLAMA_BASE_URL &

docker run --rm -it \
  # if not on mac
  # -e LLAMA_BASE_URL=$LLAMA_BASE_URL \
  # if on mac
  -e LLAMA_BASE_URL=http://host.docker.internal:9000 \
  -v "$PWD:/workspace" \
  # if on a mac
  --add-host=host.docker.internal:host-gateway \
  # optional, only do this if you want to persist settings between runs
  -v pi-agent-home:/home/appuser/.pi/agent \
  pi-sandbox
```
