# repo-connect-test-publisher

Publisher side of the `repo-connect` live test pair in
`Cairnstew-Projects`.

- Topic: `repo-connect.test`
- Subscriber: `Cairnstew-Projects/repo-connect-test-subscriber`
- Manifest: [`repo-connect.toml`](repo-connect.toml)

Or run the workflow in this repository (`Actions` -> `Publish repo-connect test
event`, or `gh workflow run publish-test.yml`). It reads `repository secret
REPO_CONNECT_TOKEN`.

Dispatch from a checkout of `repo-connect`:

```sh
REPO_CONNECT_TOKEN="$(gh auth token)" repo-connect publish repo-connect.test \
  --manifest repo-connect.toml \
  --source Cairnstew-Projects/repo-connect-test-publisher \
  --payload '{"from":"local-test"}'
```

Or run the live cell in `examples/repo_connect_smoke.ipynb`.
