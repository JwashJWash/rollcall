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
rollcall diff -f examples/web.yaml     # show what would change
rollcall apply -f examples/web.yaml    # set what should be running
rollcall get jails                     # list managed jails
rollcall delete -f examples/web.yaml   # remove the jails in the file

rollcall agent                         # background service that keeps jails matching
```

## If you know Kubernetes

| Kubernetes | Rollcall | Planned for |
|---|---|---|
| Pod | Jail | Version one |
| Container image | ZFS snapshot | Version one |
| Kubelet and controllers | `rollcall agent` | Version one |
| Volumes | `nullfs` mounts and ZFS datasets | Version one |
| Resource limits | `rctl` | Version one |
| Pod networking | VNET jails, one IP each | Version one |
| Deployment and replicas | Deployment | Version two |
| Service | Load balancing through `pf` | Version two |
| Readiness probes | Health checks | Version two |
| Ingress | HTTP routing by host and path | Later |
| API server and scheduler | API server and scheduler | Later |

Rollcall borrows the ideas and the shape of the YAML. It isn't compatible with
`kubectl`, Helm charts or existing Kubernetes manifests.

## How it works

```text
rollcall apply ──> want ──┐
                          ├──> diff ──> actions ──> zfs, jail, pf
jls, zfs ────────> have ──┘
```

`apply` saves what you want. The agent on the host compares that with what's
running every 10 seconds and fixes any difference.

- **An image is a ZFS snapshot.** Each jail runs from its own clone, so creating
  one is nearly instant.
- **Removing is explicit.** As in Kubernetes, `apply` adds and updates. Jails go
  away when you `delete` them.
- **Rollcall only removes what it made.** Its clones carry a
  `rollcall:managed=yes` ZFS property, and it won't destroy a dataset without it.
- **Changes replace jails.** When a jail's YAML changes, Rollcall recreates the
  jail. Keep data you care about outside the image.

## Load balancing

*Planned for version two.*

A Deployment runs several copies of a jail. A Service spreads traffic across
them:

```yaml
apiVersion: rollcall/v1alpha1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  template:
    labels: { app: web }
    image: nginx@v1
    command: ["nginx", "-g", "daemon off;"]
---
apiVersion: rollcall/v1alpha1
kind: Service
metadata:
  name: web
spec:
  selector: { app: web }
  port: 80
  targetPort: 80
```

```text
                          ┌──> web-1  10.0.0.10
client ──> host:80 ──> pf ├──> web-2  10.0.0.11
                          └──> web-3  10.0.0.12
```

- **`pf` does the balancing.** New connections go to each healthy jail in turn.
- **Health checks decide who gets traffic.** A jail that stops answering is taken
  out of the `pf` table and put back when it recovers.
- **Your firewall rules stay yours.** Rollcall keeps its rules in its own `pf`
  anchor.

This balances connections, not HTTP requests, so it can't route by hostname or
path. At first it will only cover traffic from outside the host.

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
main.go                 commands: diff, apply, get, delete, agent
internal/
  api/                  one file per kind
    jail.go
    deployment.go       (version two)
    service.go          (version two)
  config/               read and validate the YAML
  store/                saved YAML and assigned IPs
  system/               run commands (faked in tests)
  zfs/                  clone and destroy datasets
  jail/                 list, start and stop jails
  network/              bridge, VNET and one IP per jail
  health/               check that a jail is answering (version two)
  pf/                   load balancer rules and tables (version two)
  controller/
    loop.go             the main loop
    jail.go             keeps each jail matching its YAML
    deployment.go       keeps the right number of copies (version two)
    service.go          sends healthy jails to pf (version two)
images/                 image build scripts
examples/               sample YAML files
```

## Roadmap

**Version one: a single host**

- [ ] Load and validate the YAML
- [ ] Command runner with a fake for tests
- [ ] Clone and destroy ZFS datasets safely
- [ ] Start, stop and list jails
- [ ] `diff`, `apply`, `get` and `delete`
- [ ] `agent`, with a growing delay for jails that keep crashing
- [ ] Mounts, environment variables and logs
- [ ] VNET networking with one IP per jail
- [ ] `rctl` limits
- [ ] `rc.d` service

**Version two: load balancing**

- [ ] Labels and Deployments with replicas
- [ ] Services through `pf`
- [ ] Health checks
- [ ] Reaching a Service from jails on the same host

**Later: a cluster**

- [ ] HTTP routing by host and path
- [ ] OCI images
- [ ] API server and an agent on each host
- [ ] Scheduler that picks a host for each jail

## License

Copyright (C) 2026 Josh

Rollcall is free software, licensed under the GNU Affero General Public License,
version 3 or (at your option) any later version. It comes with no warranty. See
[LICENSE](LICENSE).
