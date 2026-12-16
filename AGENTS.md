# datalab-on-prem

Bash scripts that pull and run Datalab's on-prem inference container, for customers with a license.
There is no Python package and no release: users run the scripts from a clone. User documentation:
the README.

## Layout

| Path | What it is |
| --- | --- |
| `run-datalab-inference-container.sh` | Pulls the image for `DATALAB_MODEL` and runs it, in the foreground or with `--daemon`; `--status` and `--stop` |
| `list-images.sh` | Lists the image tags in the registry for `DATALAB_MODEL` |
| `README.md` | Prerequisites, models, configuration and recommended GPUs |

## Checks

```bash
bash -n run-datalab-inference-container.sh list-images.sh
shellcheck -S warning run-datalab-inference-container.sh list-images.sh
./run-datalab-inference-container.sh --help
./list-images.sh --help
```

CI runs none of these. Running the scripts for real needs Docker, `gcloud`, a license key and a
service account key; a GPU for useful speed.

## Rules

- Follow the [org guide](https://github.com/datalab-to/.github/blob/main/CONTRIBUTING.md). Write PR
  descriptions with the headings in the PR template.
- Title PRs as Conventional Commits, `<type>(<scope>): <description>`; the guide lists the types.
  Add a scope naming the part of the repo you changed, usually a package or top-level folder
  (`fix(cli): ...`); leave it out only when no single part fits. PRs are squash-merged, so the
  title becomes the commit message.
- Keep each PR to one change, and don't reformat unrelated lines.
- Say in the PR which checks you ran, and whether you ran the container.
- Never put a real license key, service account key or other credential in the repo, an example or
  a PR. Use placeholders such as `your-license-key` and `path/to/key.json`.
- Each script lists its options three times: the header comment, `show_help` and the code. The
  README lists them too. When you add a model or an environment variable, update every copy, in
  both scripts if both use it.
- Keep the scripts in Bash with `set -e`, as they are.
