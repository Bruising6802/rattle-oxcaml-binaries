# Rattle and OxCaml binaries

This README and [one workflow](.github/workflows/build.yml) are the entire repository. Push a `v*` tag for a clean build on native GitHub-hosted Ubuntu 24.04 runners. Main pushes are idle. [Run manually](https://github.com/Bruising6802/rattle-oxcaml-binaries/actions/workflows/build.yml) for a single target. Selecting `oxcaml-dev` reuses the published versioned compiler image by digest.

| Target | Linux | Source and checks |
|---|---|---|
| rattle | x86_64 | [Rattle and AnTT](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56). Unmodified bootstrap scripts resume Stage 1 across jobs. Stages 4 and 5 must match byte for byte. |
| oxcaml | amd64, arm64 | [5.4.0-ox9](https://github.com/oxcaml/oxcaml/tree/c4aac9393f6763c9697206a972e112eb89bcc244) via [pinned opam overlay](https://github.com/oxcaml/opam-repository/tree/5ff118a6d20fc726ca45ec51f8b2d72428c096dd). Compiles and runs native code. |
| oxcaml-dev | amd64, arm64 | OxCaml image by digest, plus base, core, core_unix, parallel, async, ppx_jane, dune, ocamlfind, ocamlformat, merlin, ocaml-lsp-server and utop. Dune links its own PPX drivers. Standalone `ppx.exe` files are omitted, and editor metadata is retained. |

## Resume after a fix

Push the fix to main, then run from this checkout. For example, reuse Stage 0 from a trusted run with the same Rattle SHA, or rebuild only the development layer.

```bash
gh workflow run build.yml --ref main -f target=rattle -f resume_run_id=50628377075 -f start_from=rattle-stage1a
gh workflow run build.yml --ref main -f target=oxcaml-dev
```

Use a recent run ID from `gh run list`. Checkpoints expire after seven days. With a run ID, `auto` chooses the furthest available checkpoint. To retry a specific job, choose `rattle-stage1a` (seed), `rattle-stage1b` (1a), `rattle-stage1c` (1b), `rattle-stages-2-to-5` (rattle-stage1-done), or `rattle-publish` (rattle_x86_64). Compilation resumes copy the seed forward. A publication retry downloads only the tested archive and image digest. For another retry, use the run that produced the needed checkpoint.

For a single-run SLSA chain, push a `v*` tag or dispatch `all` with an empty run ID and `auto`. For resumed builds, audit the earlier run’s inputs and logs alongside the publishing run’s attestation.

## Download and verify

Run in Bash with GitHub CLI, GNU tar and zstd. Archives over 1900 MiB are split to stay below GitHub’s 2 GiB asset limit. Verify every part before extraction. Each release has its own checksum file. The OxCaml example accepts either `tool=oxcaml` or `tool=oxcaml-dev`.

```bash
set -eo pipefail
repo=Bruising6802/rattle-oxcaml-binaries
download() (
  mkdir "$1" && cd "$1"
  gh release download "$1" -R "$repo"
  sha256sum -c SHA256SUMS
  for f in *.tar.zst*; do gh attestation verify "$f" --repo "$repo" --deny-self-hosted-runners; done
)
# x86_64 only
download rattle-3237c1496bb7
tar -xf rattle-3237c1496bb7/rattle-linux-x86_64-3237c1496bb7.tar.zst
./bin/rattle --help
./bin/antt --help

# Install one switch on a fresh Ubuntu 24.04 host at its compiled prefix.
tool=oxcaml-dev
release=$tool-5.4.0-ox-c4aac9393f67
download "$release"
sudo apt-get install -y build-essential libgmp-dev libzstd-dev zlib1g-dev libffi-dev git m4 pkg-config autoconf curl patch unzip rsync
archive="$release/$release-linux-$(dpkg --print-architecture).tar.zst"
# Works for a single archive or ordered .part00, .part01, ... files.
cat "$archive"* | zstd -dc | sudo tar -C / -xf -
source /etc/profile.d/00-opam.sh
ocamlopt -version
if [ "$tool" = oxcaml-dev ]; then dune --version; fi
```

## Verify and run containers

```bash
repo=Bruising6802/rattle-oxcaml-binaries
run_verified() (
  set -e
  image=ghcr.io/bruising6802/rattle-oxcaml-binaries/$1
  shift
  digest=$(docker buildx imagetools inspect "$image" --format '{{.Manifest.Digest}}')
  ref=${image%:*}@$digest
  gh attestation verify "oci://$ref" --repo "$repo" --deny-self-hosted-runners
  docker pull "$ref"
  docker run --rm "$ref" "$@"
)
run_verified rattle:3237c1496bb7 rattle --help
run_verified oxcaml:5.4.0-ox-c4aac9393f67 ocamlopt -version
run_verified oxcaml-dev:5.4.0-ox-c4aac9393f67 dune --version
```

## Audit the build

Compare the output with the workflow pins. Branches and tags can move. The default opam index and Ubuntu packages can change between builds. New release tags point to the tip of main at publication, which can advance during a build. Check the attestation’s workflow commit and corresponding run before installing.

```bash
git ls-remote https://github.com/anthropics/rattle.git refs/heads/main
git ls-remote https://github.com/oxcaml/opam-repository.git refs/heads/main
git ls-remote https://github.com/oxcaml/oxcaml.git refs/tags/5.4.0-ox9
gh run list -R "$repo" --workflow build.yml
gh run view -R "$repo" --log "$(gh run list -R "$repo" --workflow build.yml --status success --limit 1 --json databaseId --jq '.[0].databaseId')"
```
