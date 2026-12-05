# LLM-Project-data

DVC storage for [LLM-Project](https://github.com/mohamedtarek10/LLM-Project).

This repository holds no code. `dvcstore/` is a DVC remote: content-addressed
files (`files/md5/<2 chars>/<rest of hash>`) that the main project's `.dvc`
pointers and `dvc.lock` refer to. GitHub serves them over HTTPS at
`raw.githubusercontent.com`, which is what the main project's default DVC
remote reads, so `dvc pull` there needs no account or credentials.

Do not edit `dvcstore/` by hand. Publish from the main project with:

```bash
rag-publish-data -m "Describe the data change"
```
