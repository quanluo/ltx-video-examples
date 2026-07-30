# Example Recipe Contract

Create each recipe in `examples/<number>-<slug>/` with:

```text
README.md
requirements.lock or uv.lock
run.py or run.sh
config.example.yaml
assets/README.md
expected-output/README.md
```

The recipe README must include outcome, supported versions, prerequisites,
installation, exact execution steps, expected output, test record,
troubleshooting, security notes, and upstream references.

Do not merge a recipe until its command has been run in a clean environment and
the reviewer has recorded the hardware and last-tested date.
