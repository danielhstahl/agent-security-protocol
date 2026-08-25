# Example of a Level 1

From https://pi.dev/docs/latest/containerization

```sh
docker build -t pi-sandbox -f Dockerfile .

docker run --rm -it \
  -e LLAMA_BASE_URL=$LLAMA_BASE_URL \
  -v "$PWD:/workspace" \
  # if on a mac
  --add-host=host.docker.internal:host-gateway \
  # optional, do this if you want to persist settings between runs
  -v pi-agent-home:/home/appuser/.pi/agent \
  pi-sandbox
```
