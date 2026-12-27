> **Work in progress.** Rollcall is a personal tool I'm building for my own
> servers and to learn Go. It isn't usable yet, and this README describes where
> it's headed. Expect breaking changes and no promise of support. See the
> [roadmap](#roadmap) for progress.

> **AI disclosure.** The README, logo and design plan were made with help from
> Claude, an AI assistant. I also use AI to help review code. Read the code
> yourself before trusting it with your data.

<p align="center">
  <img src="assets/logo.svg" alt="Rollcall logo" width="180">
</p>

<h1 align="center">Rollcall</h1>

<p align="center"><strong>Kubernetes-style orchestration, native to FreeBSD jails.</strong></p>

Rollcall brings the Kubernetes way of working to FreeBSD. You describe the jails
you want in YAML, and Rollcall keeps the system matching that description. If a
jail dies, it comes back.

It isn't a port of Kubernetes, and it doesn't need Linux, Docker or a VM. It's
written in Go and built on what FreeBSD already has: jails, ZFS, VNET, `pf` and
`rctl`.

## Example

```yaml
# examples/web.yaml
apiVersion: rollcall/v1alpha1
kind: Jail
metadata:
  name: web1
spec:
  image: nginx@v1
  command: ["nginx", "-g", "daemon off;"]
```

```sh
rollcall plan -f examples/web.yaml     # show what would change
rollcall apply -f examples/web.yaml    # make the changes once
rollcall run -f examples/web.yaml      # keep the jails matching the file
rollcall get jails                     # list managed jails
rollcall delete -f examples/web.yaml   # remove the jails in the file
```

## If you know Kubernetes

| Kubernetes | Rollcall | Planned for |
|---|---|---|
| Pod | Jail | Version one |
| Container image | ZFS snapshot | Version one |
| Controller loop | `rollcall run` | Version one |
| Volumes | `nullfs` mounts and ZFS datasets | Version one |
| Resource limits | `rctl` | Version one |
| Pod networking | VNET jails | Version one |
| Deployment and replicas | Deployment | Later |
| Service | `pf` redirects | Later |
| API server, scheduler, kubelet | API server, scheduler, host agent | Later |

Rollcall borrows the ideas and the shape of the YAML. It isn't compatible with
`kubectl`, Helm charts or existing Kubernetes manifests.

## How it works

```text
YAML files ──> want ──┐
                      ├──> diff ──> actions ──> zfs, jail
jls, zfs ────> have ──┘
```

`rollcall run` repeats this every 10 seconds.

- **An image is a ZFS snapshot.** Each jail runs from its own clone, so creating
  one is nearly instant.
- **The file is the whole list.** Unlike `kubectl apply`, Rollcall removes jails
  it manages that are no longer in the file. Run `plan` first to see what goes.
- **Rollcall only removes what it made.** Its clones carry a
  `rollcall:managed=yes` ZFS property, and it won't destroy a dataset without it.
- **Changes replace jails.** When a jail's YAML changes, Rollcall recreates the
  jail. Keep data you care about outside the image.

## Requirements

- FreeBSD with ZFS
- Root access on the host
- Go, to build from source

> **Use a test VM.** Rollcall creates and destroys ZFS datasets. Don't run it on
> a machine with data you need while it's in development.

## Building

On FreeBSD:

```sh
go build -o rollcall .
```

From macOS or Linux:

```sh
CGO_ENABLED=0 GOOS=freebsd GOARCH=amd64 go build -o rollcall .
```

Run the tests:

```sh
go test ./...
```

Tests use a fake command runner, so they don't need FreeBSD.

## Project layout

```text
main.go               commands: plan, apply, run, get, delete
internal/config       read and validate the YAML
internal/system       run commands (faked in tests)
internal/zfs          clone and destroy datasets
internal/jail         list, start and stop jails
internal/reconcile    diff and the main loop
images/               image build scripts
examples/             sample YAML files
```

## Roadmap

**Version one: a single host**

- [ ] Load and validate the YAML
- [ ] Command runner with a fake for tests
- [ ] Clone and destroy ZFS datasets safely
- [ ] Start, stop and list jails
- [ ] `plan`, `apply`, `get` and `delete`
- [ ] `run`, with a growing delay for jails that keep crashing
- [ ] Mounts, environment variables and logs
- [ ] VNET networking and `rctl` limits
- [ ] `rc.d` service

**Later: a cluster**

- [ ] Deployments with replicas
- [ ] Services through `pf`
- [ ] OCI images
- [ ] API server and an agent on each host
- [ ] Scheduler that picks a host for each jail

## License

Copyright (C) 2026 Josh

Rollcall is free software, licensed under the GNU Affero General Public License,
version 3 or (at your option) any later version. It comes with no warranty. See
[LICENSE](LICENSE).
