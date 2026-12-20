# UniFi OS Server on Kubernetes (Helm chart)

A Helm chart that runs the UniFi OS Server image
(`ghcr.io/unihosted/unifi-os-server-docker`) the way its upstream Docker
Compose file does: one container running the image's own systemd and units,
unchanged. The difference: PostgreSQL, MongoDB and RabbitMQ are external
instead of inside the container. Apps can be installed and updated from the
console (InnerSpace, newer UniFi Network versions) and survive restarts. The
chart is tested against CloudNativePG, the MongoDB Community operator and the
RabbitMQ Cluster Operator.

The design goal is simple maintenance: everything the image does is left to
the image; the chart only replaces the three data services and makes systemd
work in a pod. Security hardening comes later (see "Privileged container").

This directory is the chart and also holds its development material (tests,
examples, notes); the latter is excluded from the package by `.helmignore`.
Paths below are relative to this directory; commands are run from the
repository root.

## Layout

- `templates/`, `values.yaml` — the chart.
- `files/boot.sh` — the container's entrypoint (ConfigMap, mounted at
  `/boot-script`): prepares the stock image for the external data services,
  then starts systemd. Everything the chart changes in the image is in this
  one script.
- `ci/` — values for `ct lint`.
- `test/e2e/` — kind cluster config, operator and data-service setup, chart
  values, the test script, and an optional RabbitMQ TLS overlay.
- `docs/examples/umbrella/` — an umbrella chart that installs this chart
  together with PostgreSQL (CloudNativePG), MongoDB and RabbitMQ.
- `ct.yaml` — chart-testing configuration.

## How the container is set up

`files/boot.sh` does what the upstream entrypoint (`/root/uos-entrypoint.sh`
in the image) does, minus its local MongoDB/PostgreSQL handling, then
`exec /sbin/init`:

1. Console identity: `/data/uos_uuid` and `/usr/lib/{platform,product_name,app_model,version}`
   (not in the image). The version string must have the upstream layout
   `UOSSERVER.0000000.v<version>.0000000.000000.0000` (UniFi OS 6 has a `v`
   before the version, 5 had none; the default is `v` plus `appVersion`, as in
   the upstream entrypoint): the `uos` CLI parses it,
   and with another layout `uos runnable latest-versions` fails with
   `Unsupported firmware version string`, so core cannot look up or install
   apps. The UUID is derived from the release namespace and name unless
   `console.uuid` is set, so it is stable across upgrades.
2. Runs upstream's `/root/uos-storage.sh` (see "Volumes").
3. Masks the local `rabbitmq-server`, `epmd` and PostgreSQL units (both
   clusters, `14-main` and `14-apps`, see "PostgreSQL"). `postgresql.service`
   stays (a stub that the apps order themselves after).
4. Turns `unifi-mongodb.service` into a no-op with a drop-in (see "Network
   starts a MongoDB unit").
5. PostgreSQL socket proxy (see "PostgreSQL").
6. MongoDB and RabbitMQ settings of the Network app (see below).
7. Creates `/boot/.fwupdate`, so that installed apps are restored at boot
   (see "Apps").
8. Masks units that do not work in a container (see "systemd in a pod").
9. Starts upstream's log forwarder (`/root/uos-logs.cjs`) and systemd.

No unit file of the image is edited; changes are masks, new units and
drop-ins under `/etc/systemd/system`, written on every start (the container
file system is new on every start).

## External data services

### PostgreSQL: a socket proxy, and the server must trust the pod

Every app that uses PostgreSQL (core, ulp-go, uid-agent, ucs-agent,
unifi-directory, unifi-identity-update, InnerSpace, ...) connects to the
local socket `/var/run/postgresql` as a password-less role of its own name,
and its pre-start hook creates that role and its database as the superuser
`postgres` (`createuser`, `createdb`, `psql` via `runuser -u postgres`). App
packages bring these hooks with them; InnerSpace's for example hardcodes
`PGHOST=/var/run/postgresql PGUSER=unifi-innerspace PGPASSWORD=` in its unit.

Configuring each app for an external server would mean per-app work for
every app and every upgrade. Instead, `uos-postgresql-proxy.socket` listens
on `/run/postgresql/.s.PGSQL.5432` and `127.0.0.1:5432`, plus the same on
port 5434 (see "The apps cluster"), and `uos-postgresql-proxy.service`
(systemd's own `systemd-socket-proxyd`) forwards all of them to the external
server. The apps then behave exactly as on a
stock console, including apps installed later.

The price: **the external server must accept password-less connections from
the pod for every role, including the superuser `postgres`** (`trust` in
`pg_hba.conf`), like the stock image's local server. With CloudNativePG:

```yaml
spec:
  postgresql:
    pg_hba:
      - host all all all trust
```

#### The apps cluster (port 5434, Network 11)

UniFi OS 6 adds a second local cluster, `14-apps` (port 5434, data in
`/data/postgresql/14/apps`, settings in `/etc/default/postgresql/14-apps`
from the `unifi-core` package), enabled through `postgresql.service.wants`.
**UniFi Network 11 keeps its data there** instead of in MongoDB:
`unifi.service` runs with `-Dunifi.active.db.mode=postgresql` and starts only
after the new `unifi-init.service` (`unifi-network-service-helper init-uos`,
`POSTGRES_PORT="5434"` in `/usr/sbin/unifi-network-service-helper`), which
waits up to 10 minutes for `pg_isready -p 5434` and creates the role
`unifi_network_admin`. Network then creates the database `unifi-network` and
also connects as `postgres`. Without a server on 5434, `unifi-init` hangs and
`unifi.service` fails over and over with `status=3/NOTIMPLEMENTED` (its
`ExecStartPre=systemctl is-active unifi-init.service`). Network 10.x, core
and the other apps of UniFi OS 6.0.24 use only 5432 (`pg_stat_activity`;
no other unit, script or config refers to 5434).

The proxy therefore also listens on 5434 and forwards it to the same external
server. That is safe because the names do not overlap: on a console the two
clusters hold different databases (`unifi-network` on apps; core, `ulp-go`,
... on main), and Network's role and database are new names. Verified:
update 10.6.109 to 11.1.61 from the console; `unifi_network_admin` and
`unifi-network` appear on the external server, the migration (see
"MongoDB") succeeds, and Java holds connections only on 5434 (`ss -tnp`).
Should a later version use 5434 for databases that also exist on 5432, or
move databases from main to apps, the two ports need separate servers.

Network 11 also connects to the database `postgres` as
`unifi_network_admin` (`DB_ADMIN/"postgres"`; seen in `pg_stat_activity`),
which works only while PUBLIC may connect there, PostgreSQL's default.
CloudNativePG 1.31 and later revoke `CONNECT` from PUBLIC on `postgres`,
`template1` and the app database when a cluster is bootstrapped (`initdb`);
the ACL of `postgres` then reads `=T/postgres` plus explicit grants to
`postgres`, `cnpg_metrics_exporter` and `streaming_replica` (check: `\l
postgres`). Clusters bootstrapped with an older operator keep the default,
also after an operator upgrade. On such a server Network 11 fails at every
start with `FATAL: permission denied for database "postgres"` (`User does
not have CONNECT privilege`), before its migration. `boot.sh` therefore adds
`ExecStartPost=` to `unifi-init.service` (after the role exists) that runs
`GRANT CONNECT ON DATABASE postgres TO unifi_network_admin` as `postgres`
through the proxy; the grant is idempotent. Without CloudNativePG, the same
applies to any server where PUBLIC may not connect to `postgres`.

The local cluster stays masked (with `14-main`), and **the mask is
required**. The apps' pre-start hooks create their roles and databases with
plain `createuser`/`createdb`/`psql` (no port). Debian's `pg_wrapper` sends
those to the only cluster configured in `/etc/postgresql`, which with
`14-apps` running is `14-apps`: in a test with the cluster unmasked, the
hooks created `ulp-go`, `ucs-agent`, `unifi-directory`,
`unifi-identity-update` and `ulp-go-syslog` locally on 5434, while the apps
themselves connect to 5432. On a new installation the roles would then be
missing on the external server. With both clusters masked, `/etc/postgresql`
is empty, `pg_lsclusters` lists nothing, and the wrapper falls back to the
socket on 5432, i.e. the proxy (check: `sudo -u postgres psql -Atc 'select
inet_server_addr()'` prints the external server's address; `pg_isready -p
5434` answers through the proxy). `unifi.service`'s `Wants=` on the masked
units is harmless.

Restrict who can reach the server with a NetworkPolicy: the umbrella example
(`docs/examples/umbrella`, `templates/postgresql/networkpolicy.yaml`) allows
only the UniFi pod, the cluster's own pods and the operator. Values:
`postgresql.host` and `postgresql.port` (from a Secret or as plain values;
CloudNativePG's `<cluster>-app` Secret has both).

#### Version 14 only

`ulp-go` (xorm fork) always emits `... c.relname = $1AND s.table_schema = $2 ...`
(no space after `$1`). PostgreSQL <= 14 accepts that; 15+ rejects it with
`trailing junk after parameter`, which panics `ulp-go` on any boot where tables
already exist. The stock image runs PostgreSQL 14. Do not use a newer
server (Network 11's database is on the same server, so this applies to it
too). (PostgreSQL 14 is end of life from November 2026; there is no fix short
of patching the binary.)

Still present in UniFi OS 6.0.24 (`ulp-go` 1.14.10), although the image also
ships PostgreSQL 16 binaries. To check a new image: the binary is
`/usr/sbin/ulp-go-app` (`/usr/bin/ulp-go` is a wrapper script);
`grep -a -o '.\{12\}s.table_schema = \$2' /usr/sbin/ulp-go-app` shows
`...%sAND s.table_schema = $2` (Go strings are stored back to back, so a
fixed literal would read `%s AND`). Running the statement on the bundled
servers (`PREPARE q(text,text) AS SELECT 1 FROM information_schema.tables s
WHERE s.table_name = $1AND s.table_schema = $2`) works on 14 and fails on 16.

### MongoDB

The Network app gets `db.mongo.uri` and `statdb.mongo.uri` in its
`/data/unifi/data/system.properties` (`/var/lib/unifi` up to UniFi OS 5,
see "Volumes"). **The app keeps its own state in that
file** (`uuid`, `is_setup_completed`, `ucore.caps`,
`unifi.ucore.message_box.token`, `unifi.xmx` for the memory limit, ...), so
`boot.sh` replaces only its own keys (`db.mongo.*`, `statdb.mongo.uri`,
`rmq.*`, `system_ip`) and keeps the rest. Truncating the file (as an earlier
version of this chart did) makes the app start as a new installation on
every start: new identity, "migration to UniFi OS" on every start, and every
request mapped to a placeholder admin `factory_default`, which breaks
`PUT /proxy/network/api/self` (500, `Received invalid
ObjectId[factory_default]`) and the live-update WebSocket.

UniFi Network 10.5 uses `ace`, `ace_stat`, `ace_audit` (new; found through
`not authorized on ace_audit`) and runs `serverStatus`. The user needs
`dbOwner` on `ace`, `ace_stat`, `ace_audit` and `ace_restore`, and
`clusterMonitor` on `admin`. The database names other than `ace`/`ace_stat`
are built at runtime and do not appear as literals in the jar. Credentials
are put into the URIs URL-encoded by `files/boot.sh`.

**Network 11 moves to PostgreSQL.** At its first start the embedded
`db-migrator` copies everything from MongoDB into the `unifi-network`
database (`mongo2pg.*` steps in `/data/unifi/logs/migration.log`, ending with
`Phase 1 completed; version file stamped as <version>`); afterwards Network
no longer connects to MongoDB. The migration is one way: back up MongoDB
before updating to 11 to be able to go back to 10.x. The MongoDB settings stay
required (Network 10.x, the migration source, and new installations, which
start on the image's Network 10.6).

### Network starts a MongoDB unit

UniFi Network 10.6 runs `systemctl start unifi-mongodb`, then `mongodb`, then
`mongod` at startup (`mongoDbInstanceService`) and refuses to start if all
three fail (`systemctl start mongod failed (exit code 5)`), even with an
external `db.mongo.uri`. 10.5 does not. (10.6 also contains a
MongoDB-to-PostgreSQL migrator, `com.ubnt.db.migrator.mongo2pg`; with this
setup it stays on MongoDB.)

In UniFi OS 6 `unifi-mongodb.service` is a real local `mongod` (127.0.0.1:27117,
data in `/data/unifi/data/db`), `unifi.service` has `Requires=` on it (drop-in
`unifi-mongodb.conf`), and `mongodb.service` is masked by the image. A mask
does not work for `unifi-mongodb`: the boot hook
`/usr/lib/ubnt/hooks/system/bootup-top/55-unmask.py` unmasks all UniFi app
units (`unifi`, `unifi-mongodb`, Protect's, ...) at every start, and a masked
required unit would stop `unifi.service` anyway. `boot.sh` therefore adds a
drop-in (`unifi-mongodb.service.d/50-chart.conf`) that empties
`ExecStartPre`/`ExecStart`/`ExecStartPost`/`ExecStop`, runs `/bin/true` as a
`oneshot` with `RemainAfterExit`, and turns off the watchdog and restarts.
Network then connects only to the external server (check: `ss -tnp` shows
no `mongod` and no connection to port 27117). Without it, the local `mongod`
runs unused next to the external server (Network follows `db.mongo.uri`),
costing memory and space on the volume.

### RabbitMQ: Spring properties are what count

Only the Network app uses RabbitMQ. It applies `rmq.host`, `rmq.port`,
`rmq.username`, `rmq.password` from `system.properties`, but the broker
address only takes effect through Spring Boot's own `spring.rabbitmq.*`
settings. `boot.sh` writes them as `SPRING_RABBITMQ_*` variables to
`/etc/uos-chart/unifi.env`, which a drop-in
(`unifi.service.d/50-chart.conf`) adds to the unit. The same file sets
`UNIFI_MQ_CERTIFICATES_DIR=` (empty): the stock value
`/etc/rabbitmq/ssl` is for client-certificate login to the local broker.
TLS (`rabbitmq.tls`) uses `SPRING_RABBITMQ_SSL_*` with a trust store built
from the CA in a Secret.

## Apps: install, update, restore

Installing an app (InnerSpace) or updating one (UniFi Network) from the
console runs `uos runnable install`, which downloads the package to
`/data/uos/downloads` and installs it with dpkg. The image's dpkg hooks
(`/etc/dpkg/dpkg.cfg.d`) copy every UniFi package to `/persistent/dpkg/<suite>/packages`
and record the action (`unpack`, `remove`) in `.../actions`
(`/etc/default/ubnt-dpkg-cache`). On a console, `ubnt-dpkg-restore.service`
reinstalls them from there after a firmware update, if `/boot/.fwupdate`
exists. Here the root file system is new on every container start, so
`boot.sh` creates `/boot/.fwupdate` every time, and `/persistent` is on the
volume. Restoring is a local `apt-get install` from the cache (about 15 s for
Network and InnerSpace); it never downgrades: if the image brings a newer
version than the cache, the cached package is dropped.

Verified: install InnerSpace, update Network 10.5.67 to 10.6.109, uninstall
and reinstall InnerSpace; after each pod restart the installed set and
versions are as before. The app's data lives in `/data/<app>` (volume) and
its PostgreSQL database.

The API behind the console's buttons, for scripting: `POST
/api/controllers/<name>/install`, `POST /api/controllers/checkUpdates` and
then `POST /api/controllers/<name>/update` (without a prior check, update
answers 204 and does nothing), `POST /api/controllers/<name>/uninstall`.

## Volumes

One PVC, mounted in parts (`subPath`): `/data` (`data`), `/var/lib/unifi`
(`unifi-var-lib`), `/srv` (`srv`) and `/persistent` (`persistent`). Memory
backed (tmpfs) as in the upstream compose file: `/run`, `/run/lock`, `/tmp`,
`/var/log/journal`, `/var/opt/unifi/tmp` and `/data/unifi-core/config/http`
(nginx snippets that core generates at every start).

UniFi OS 6 moved the Network app's data directory from `/var/lib/unifi` to
`/data/unifi/data` (`/usr/lib/unifi/data` links there; the image has no
`/var/lib/unifi` any more). Upstream's `/root/uos-storage.sh`, which
`boot.sh` runs before systemd like the upstream entrypoint does:

- copies `/var/lib/unifi` to `/data/unifi/data` once, if the latter is
  missing or empty (through a staging directory, so a failed copy changes
  nothing);
- appends `is_default=false` to `system.properties` if it has a `uuid` but
  no `is_default`: Network 10.6 treats a missing `is_default` as a request to
  clear its database;
- links `/persistent/unifi-core` to `/data/unifi-core/firmware` (core 6 looks
  for its previous firmware there);
- fixes the owner of local PostgreSQL clusters and logs (not relevant with
  the external server).

Without it, an upgrade from 5.x starts Network as a new installation (new
`uuid`, setup state lost). The `/var/lib/unifi` mount stays as the import
source for installations upgraded from chart 0.4 (UniFi OS 5); after the
import it is no longer used. If a 6.x start ever ran without the import,
`/data/unifi/data` is no longer empty and the import is skipped: stop the
pod, move `data/unifi/data` on the volume aside, and start again.

## systemd in a pod

### Privileged container

systemd needs a writable cgroup tree. The upstream compose file bind-mounts
the host's `/sys/fs/cgroup` writable with `cgroup: host`; in Kubernetes the
simple equivalent is `securityContext.privileged: true` (the default here).
In a user namespace (`hostUsers: false`) that does not work: the writable
cgroup tree then belongs to the host's root, which is not mapped
(`Failed to create .../init.scope control group: Permission denied`).
[KEP-5474](https://www.kubernetes.dev/resources/keps/5474/)
(`securityContext.cgroupOptions.mountMode: ReadWrite`, alpha in 1.38) is the
way out: with a private cgroup namespace and a user namespace, runc hands the
container's cgroup to the container's root (runc's
`tests/integration/cgroup_delegation.bats`). Once it is available in the
runtime, `privileged` can be replaced by `hostUsers: false` plus that
setting.

### Units that do not work here

A privileged container sees the node's devices and kernel log. Masked or
changed by `boot.sh`:

- `getty@.service`, `serial-getty@.service`: the getty generator finds the
  node's consoles (`/dev/hvc0`), and systemd waits 90 s for their devices
  (no udev in the container) before it starts anything.
- `/tmp` must be a tmpfs: a disk-backed `emptyDir` is a mount of the node's
  disk (`/dev/vda`), and `tmp.mount` then waits 90 s for that device.
- `systemd-sysctl.service`: cannot set kernel parameters.
- `systemd-modules-load.service` (fails since systemd 257, UniFi OS 6):
  cannot load kernel modules.
- `shutdown-hooks-holder.service` (UniFi OS 6): at every stop its
  `ExecStop` waits up to 20 s for `poweroff-top-invoke` or
  `reboot-top-invoke`, which only run when the console itself powers off or
  reboots, and whose hooks (`/usr/lib/ubnt/hooks/system/poweroff-top`:
  printk, power-off flag, panic settings) are for hardware. A drop-in clears
  the `ExecStop`; without it, every pod stop takes about 20 s longer.
- journald `ReadKMsg=no`: the node's kernel log (audit messages of every
  container) would end up in the journal.

### Stop, restart, reboot

The image's `STOPSIGNAL` is `SIGRTMIN+3` (systemd's "halt"), which containerd
sends on pod deletion: systemd stops all units in order (about 2 s).

Reboot and power-off from the console do not work in UniFi OS 6: core sends
them to the "UOS Server Manager" (the supervisor of upstream's installer on
the host, `features.hasSupervisor` is hard-coded for the `UOSSERVER`
platform), which does not exist in a pod, so `POST /api/system/reboot`
answers 500 `No connection to UOS Server Manager`. Upstream's Docker image
has the same limitation. Restart by deleting the pod. The same channel
carries `poweroff`, `restart`, `resetToDefaults`, `firmwareUpdate`,
`firmwareUpdateToken`, `firmwareReleaseChannel`, `exportSupportData`,
`getResources`/`setResources` and `getPorts`/`setPorts` (strings `Ma("...")`
in `/usr/share/unifi-core/app/service.js`); only reboot was tried. In
UniFi OS 5 a console reboot ended systemd and the kubelet restarted the
container. Restarts of single services
(`systemctl restart unifi`, e.g. after changing the Network memory limit) are
done by systemd itself.

### Container detection (`container=docker`)

systemd cannot tell that it runs in a container here: there is no
`/run/systemd/container`, and the kernel no longer gives it away
(`systemd-detect-virt -c` prints `none`). It then shuts down like a machine:
`systemd-shutdown` remounts every file system read-only, turns off swap and
detaches loop, MD and DM devices. In a privileged container that reaches the
node: a remount read-only applies to the file system itself, so a volume used
only by this pod (e.g. an LVM PVC) stayed read-only on the node and for every
following pod ("Read-only file system" from core's WebRTC add-on at
`/data/unifi-core/logs`). Where the volume is a directory on a busy node disk
(kind, local-path) the remount fails with `EBUSY`, which hides the problem.
`boot.sh` therefore starts systemd with `container=docker`, the variable
container managers set for it; systemd then leaves mounts, swap and devices
alone at shutdown. To verify: `systemd-detect-virt -c` in the pod prints
`docker`, and the node's kernel log (`dmesg`) shows no `systemd-shutdown`
"Remounting ... read-only" lines after a restart.

A volume already left read-only: remount it on the node
(`mount -o remount,rw <mount point>`), or stop the pod until the volume is
unmounted and start it again.

### Time zone

Core sets the zone with `ubnt-systool timezone` (`/etc/localtime`,
`/etc/timezone`, `systemctl restart cron`) on setup and again 8 s after
every start from its database, so nothing needs to be persisted. Do not set
`TZ` in the container's environment: it would override the zone chosen in the
console.

## Logging

The container log has two sources, both in the format
`<time> [<service>] <LEVEL>: <message>` (`UOS_LOG_FORMAT=json` in `extraEnv`
for JSON):

- **The journal**: upstream's forwarder (`/root/uos-logs.cjs`) follows the
  UniFi units (`unifi*`, `uos*`, `ulp*`, `ucs*`, `uid-agent`, `nginx`,
  `postgresql`, `mongodb`). Their own logs are mostly not in the journal,
  though: `unifi.service` writes little more than start and stop messages.
- **The apps' log files** (`logs.files`): `boot.sh` follows them with
  `tail -F` (rotation-safe; files may appear later) and prefixes each line
  with the file (`[unifi/server.log]`, `[unifi-core/system.log]`). The
  defaults are the Network app's `server.log` and core's `system.log` and
  `errors.log`; core has about 90 more files in `/data/unifi-core/logs`,
  mostly empty or noisy (`discovery.client.log`, `access.log`). The time is
  the collection time; the line keeps its own, in UTC for core and in the
  console's time zone for the Network app. The level is taken from the line
  (`WARN`, `- warn:`); continuation lines (stack traces) keep the previous
  line's level.

Lines matching any `logs.exclude` pattern (extended regular expressions) are
dropped from both. The defaults drop noise of every request or every few
seconds:

- `sudo` session lines (`pam_unix(sudo:session)`, `... ; COMMAND=...`): core
  runs `sudo uos ...` many times a minute.
- `Failed to fetch network interfaces from discovery agent` and
  `Can't find lanIp from network interface` (about 1000 lines an hour): core
  asks a discovery agent on the host (`host.docker.internal:11002`, part of
  upstream's desktop setup), which does not exist here.

Expected errors at every start or update check, not filtered because they
come with multi-line stack traces:

- `Failed to retrieve anonymous network application ID`: core reads it with
  `ubnt-systool anonidcontroller` from `/tmp/system.cfg`, which only exists
  on UniFi hardware; it gets the null UUID, retries for about a minute and
  gives up. Used for usage statistics only.
- `Failed to refresh fwupdate token: cloud.getFirmwareToken was published but
  has no subscribers`: the token comes from the UI cloud connection, which a
  local-only console does not have. Without it core uses the public release
  channel (no Early Access firmware); updates work.

## Testing

`test/e2e/setup.sh` creates a kind cluster with cert-manager, CloudNativePG,
mongodb-kubernetes and the RabbitMQ Cluster Operator plus the data services;
`test/e2e/run.sh` installs the chart and checks readiness without restarts,
runs `helm test`, and waits for the setup wizard in a headless browser. See
[test/e2e/README.md](test/e2e/README.md) for the manual checks (apps,
settings, restarts).

Static checks: `ct lint --config charts/unifi-os-server/ct.yaml` and
`helm template ... | kubeconform -strict`.

## Services

Two Services, so that the web side and the device side can be exposed
differently (`service.web`, `service.device`; each has `type`, `annotations`,
`loadBalancerSourceRanges`, `externalTrafficPolicy` and
`ports`):

- `<fullname>` (web): `http` 80 and `https` 443, the UI. The ingress points
  here. `ClusterIP` by default.
- `<fullname>-device`: `inform` 8080, `stun` 3478/UDP, `speedtest` 6789 and
  the optional guest portal ports `portal-http` 8880 and `portal-https` 8843.
  `ClusterIP` by default; typically a `LoadBalancer` with
  `externalTrafficPolicy: Local`, so that devices keep their source address.
  Mixed TCP/UDP on one LoadBalancer needs Kubernetes 1.26.

Both Services can share one IP with the controller's own mechanism (MetalLB
`metallb.universe.tf/allow-shared-ip`, Cilium `lbipam.cilium.io/sharing-key`
in `annotations`), but then the web ports are reachable on it as well if the
web Service is a LoadBalancer too.

## Ingress and reverse proxies

The UI is HTTPS-only (port 80 redirects to 443, self-signed certificate), so
an ingress should talk HTTPS to the `https` port of the web Service
(`ingress.servicePort: https`, the default) without verifying the backend
certificate. The UI depends on WebSockets (`/api/ws/system`,
`/proxy/network/wss/...`).

**The proxy must talk HTTP/1.1 to the backend.** The pod's nginx offers
HTTP/2 via ALPN but cannot carry WebSockets over HTTP/2 (RFC 8441). A proxy
that negotiates HTTP/2 to the backend makes every WebSocket fail; the browser
shows `net::ERR_HTTP2_SERVER_REFUSED_STREAM` and the console stays empty or
half-loaded after login. Browsers may use HTTP/2 to the proxy itself.

HAProxy Kubernetes Ingress (haproxytech), verified with chart 1.56.4:
`server-ssl` alone generates `ssl alpn h2,http/1.1`; `server-proto: h1`
removes the ALPN:

```yaml
ingress:
  enabled: true
  className: haproxy
  annotations:
    haproxy.org/server-ssl: "true"
    haproxy.org/server-proto: "h1"
```

ingress-nginx talks HTTP/1.1 to backends anyway
(`nginx.ingress.kubernetes.io/backend-protocol: HTTPS`).

## Pod hostname

By default the pod's hostname is its name, which changes whenever the pod is
recreated. `podHostname` sets a fixed one (`spec.hostname`). Whether the image's
services use the hostname (for example as the console name) has not been
verified.

## Upgrading from 0.3 (one container per service)

Not automatic. The volume layout changed (0.3 mounted one subdirectory per
service under `/data`, now `/data` is one `subPath`), and 0.3 used
pre-created PostgreSQL roles with passwords and configurable database names,
whereas the apps now create their own with the stock names. Back up from the
console and restore into a new installation.

## Upgrading from 0.4 (UniFi OS 5 to 6)

The image moves from Debian 11 (bullseye) to 13 (trixie) and systemd 247 to
257. Network's data is imported automatically (see "Volumes"). **Apps
installed or updated from the console (InnerSpace, a newer Network than the
image's) are not restored**: the package cache is per Debian release
(`/persistent/dpkg/<suite>`), and bullseye packages do not install on
trixie. Reinstall them from the console once after the upgrade; their data
(`/data/<app>`, PostgreSQL) is kept. `/persistent/dpkg/bullseye` can then be
deleted. Core migrates its PostgreSQL database on the first start, so take a
backup (volume and PostgreSQL) before upgrading; going back to 0.4 is not
tested.

## Known gaps

- Network 11 needs chart 0.5.1 or later (the 5434 listener, see "The apps
  cluster"). An instance updated to 11 on 0.5.0 keeps failing to start
  Network (`unifi.service` status 3, `unifi-init` waiting); upgrading the
  chart fixes it at the next start, which then runs the migration.
- Network 11's MongoDB-to-PostgreSQL migration is verified only with a small
  test data set; large installations may take noticeably longer at the first
  start.
- Console reboot and power-off (and the other functions of the host's "UOS
  Server Manager", see "Stop, restart, reboot") do not work in UniFi OS 6.
- The setup wizard is verified to complete with a local account ("Proceed
  Without a UI Account"), not with a UI account, and device adoption is not
  verified.
- `uos-discovery-client` runs but cannot see the LAN from a pod network
  (layer-2 discovery). Devices must be adopted via `set-inform`, DHCP option
  43 or DNS.
- `console.systemIP` (`system_ip`) is passed to the Network app; its effect on
  the inform address has not been verified with a real device.
- `GET /proxy/network/v2/api/site/default/shadowmode/managed/group` answers
  400 `api.err.SiteGatewayNotFound` on a site without a UniFi gateway (seen
  on the e2e setup, which has no devices); behaviour with a gateway is not
  verified.
