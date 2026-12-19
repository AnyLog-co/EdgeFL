# EdgeFL Large-Scale Evaluation Harness

Runs CFL/DFL federated-learning benchmarks at varying scale (Tiers of 5/10/15/30
Nodes) on a single machine, and writes per-Run result CSVs.

Quick vocabulary: a **Node** is one participant (node_server + operator + Postgres); a
**Run** is one end-to-end benchmark execution; a **Config** is its parameter set
(mode, node count, rounds, ...); a **Tier** is a node-count band (5/10/15/30); the
**Harness** is this orchestration layer; the **Benchmarker** is the metrics pipeline
it consumes (`platform_components/benchmarking/`).

Validated end-to-end on Apple Silicon: 5-Node CFL/DFL (July 2026), and 10-Node CFL/DFL
(August 2026), AnyLog backend, MNIST. MedMNIST on sqlite operators was validated at 10
Nodes (CFL and DFL).

New here? [QUICKSTART.md](QUICKSTART.md) has the short version of setup and the
infra-up, seed, run commands.

## One-time setup

1. **Docker Desktop** with **host networking enabled**
   (Settings → Resources → Network → "Enable host networking"). The AnyLog stack
   binds everything to 127.0.0.1 — no host networking means nothing can talk.
2. **AnyLog license + image + compose repo** — follow
   `AnylogNetworkSetup/AnyLog-Setup.md` sections 2–5:
   - an `anylogco/anylog-network` image for the tag in `host_profile.ANYLOG_TAG`
     (unset = the compose repo's Makefile default). The repo is private: `make login`
     in the compose repo, or `docker load < AnyLog-ARM.tar` for a pre-built tag.
   - clone `github.com/AnyLog-co/docker-compose` on branch **`pre-develop`** and point
     `host_profile.ANYLOG_COMPOSE_DIR` at it. No config edits are needed: the harness
     generates `docker-makefiles/edgefl-master/` and `edgefl-operator<i>/` from the
     committed `anylog-master` / `anylog-operator1` configs. (The guide's roy-local
     steps no longer apply.) Add `docker-makefiles/edgefl-*/` to the repo's
     `.git/info/exclude` so the generated dirs stay out of `git status`.
   - license: `pre-develop`'s `deploy.sh` normally runs an interactive acceptance
     prompt on first `make up`. The harness skips it by putting
     `LICENSE_KEY=$ANYLOG_LICENSE` in the generated configs (deploy.sh's own
     "key already in the config" path). Run one `make up` by hand in the compose repo
     first if you need to accept the license terms yourself.
   - export `ANYLOG_LICENSE` from your shell profile. **An expired license shows up
     as the master idling with no processes** — check expiry first when nothing works.
3. **Python env** — the repo venv with `requirements.txt` plus
   `torch torchvision tensorflow scikit-learn python-dotenv uvicorn fastapi`.
4. **Host profile** — per-machine values:

   ```bash
   cp edgefl/harness/host_profile.example.py edgefl/harness/host_profile.py
   # edit GITHUB_DIR, ANYLOG_COMPOSE_DIR; PYTHON_BIN should point at the venv python
   ```

## Running

Everything is `python -m harness ...` from the `edgefl/` directory (venv active,
`ANYLOG_LICENSE` exported).

```bash
# Bring up master + N operators + N Postgres shards, then insert MNIST into each shard
python -m harness infra-up --nodes 5 --seed

# One Run against that infra (CFL here; results + logs land under harness/runs/)
python -m harness run --mode cfl --nodes 5 --rounds 10

# DFL (self-start + cold-start are implied by the mode)
python -m harness run --mode dfl --nodes 5 --rounds 10

# MedMNIST (sqlite operators): pass --dataset to infra-up, seed AND run. The dataset's
# database is created by infra-up, so operators only serve the dataset they were started
# for. See QUICKSTART.md, "MedMNIST on sqlite".
python -m harness infra-up --nodes 10 --dataset medmnist --seed
python -m harness run --mode cfl --nodes 10 --rounds 3 --dataset medmnist --keep-servers

# Leave the servers up after a completed run, for inference (curl or the GUI in
# gui/edgefl-gui). They are detached from the terminal and stop on the next harness
# command, or with `python -m harness stop`.
python -m harness run --mode cfl --nodes 5 --rounds 10 --keep-servers

# The default Config sweep across Tiers (full rebuild + reseed at each tier boundary)
python -m harness suite --tiers 5,10

# Print the plan + render env files, but launch nothing
python -m harness suite --tiers 5 --dry-run

# Stop containers (add --volumes to also wipe blockchain + Postgres data)
python -m harness infra-down --nodes 5

# Stop leftover aggregator/node_server processes (they run on the host, not in Docker,
# so infra-down doesn't touch them). A normal `run` cleans up after itself; this is
# for runs that were interrupted or servers started by hand.
python -m harness stop
```

`run` and `suite` check that the server ports (8080 aggregator, 8081.. nodes) are free
before doing anything, and exit naming whatever holds each one. They check first
because a failed attempt triggers a full infra rebuild + retry, which would wipe the
stack over a problem a rebuild can't fix.

The default per-tier sweep lives in `tier_sweep()` in `__main__.py` — edit it there.

**Seed at least as many rounds as the run's `--rounds` (`--seed-rounds`).** `seed` and
`infra-up --seed` take `--seed-rounds N`, the number of rounds of data inserted. The default
is the dataset's own: 10 for MedMNIST (each round adds 512 train + 64 test slides per
operator), 20 for MNIST. A node trains round *r* on rows tagged with recent round numbers, so
a run longer than the seed finds no rows for the later rounds: the nodes log
`No rows yet for medmnist_train (attempt n/15)` and stall. Examples:

```bash
python -m harness seed --nodes 10 --dataset medmnist --seed-rounds 15     # for a 15-round run
python -m harness infra-up --nodes 10 --dataset medmnist --seed --seed-rounds 15
```

Re-running `seed` inserts everything again (duplicate rows). To extend an existing MedMNIST
seed, publish only the missing rounds with the publisher's `--first-round` (here rounds
11-15 to 10 operators; `--samples-per-round` is 512 x operators, test is 64 x operators):

```bash
cd edgefl/data/medmnist
python publish_medmnist_info.py 127.0.0.1:32149,127.0.0.1:32249,127.0.0.1:32349,127.0.0.1:32449,127.0.0.1:32549,127.0.0.1:32649,127.0.0.1:32749,127.0.0.1:32849,127.0.0.1:32949,127.0.0.1:33049 \
  --db-name mydb --first-round 11 --num-rounds 15 \
  --samples-per-round 5120 --test-samples-per-round 640
```

**`--min-params` (default: the node count).** `run --min-params N` sets how many submodels
must be in before a round is aggregated. Left off, it equals `--nodes`, so a 10-node run
shows `mp10` in its name and `minParams=10` in each node's startup log. It must be between 1
and `--nodes`. The harness writes it as `MIN_PARAMS` into every node's env file.

- **CFL:** the harness also sends it to the aggregator's `/start-training`, which waits for N
  submodels per round (capped to the number of active nodes). The nodes' own `MIN_PARAMS` is
  not used.
- **DFL:** each node waits until N submodels of its round are in before it aggregates. There
  is no timeout, so `Waiting for 10 peer submodels` is followed by `Aggregated 10 submodels`.
  If a peer dies, the others wait for it until the run's no-progress timeout or process-death
  check fails the run.
- **Ledger sync:** a node reads its peers' submodel policies from its own operator's copy of
  the blockchain, which syncs from the master every `BLOCKCHAIN_SYNC`. The AnyLog template
  uses `60 second` (a policy took ~46 s to reach another operator), so the harness writes
  `5 second` into the generated operator configs. That needs a fresh `infra-up`. Before the
  wait was made strict, nodes gave up after ~10 s and aggregated 1-7 submodels. A 10-node,
  5-round MedMNIST run now gives every node 10 in every round and takes ~300 s (the soft
  threshold took ~340 s), with ~16 s between rounds spent waiting for peers. The master pushes
  every policy to all N operators, so the harness gives the master 32 TCP threads instead of
  the template's 6. With 6 the pushes queued up and that wait was 60-78 s per round. `grep Aggregated logs/node*.log`
  in a run folder shows what each node got.
- **Re-running on the same infra:** the ledger keeps the previous run's submodels under the
  same run id, so a repeat run with the same `--rounds` is judged complete within seconds and
  its nodes are killed mid-training. `infra-down --volumes` and `infra-up` between runs.
- **Completion does not depend on it for DFL:** a DFL run ends when all nodes have published at
  `--rounds`. A CFL run ends when at least `min(min_params, nodes)` submodels exist at the last
  round. The suite's DFL drift variants use `nodes - 1`.

## What a Run produces

`edgefl/harness/runs/<utc-timestamp>_<run_id>_a<attempt>/`:

| artifact | meaning |
|---|---|
| `env/*.env` | the generated env file each server was launched with |
| `logs/*.log` | per-server stdout+stderr (uvicorn + training logs) |
| `results.csv` | raw `fl_benchmarks` rows for this run_id (long format) |
| `manifest.json` | config + status + reason + timings — the machine-readable record |

CSV columns: `node, training_index, round_number, metric_name, metric_value, time`
(+ AnyLog bookkeeping columns). `training_index` == `run_id` == the blockchain index,
so every run is isolated on-chain and in the results table.

Timing metrics recorded per round: `polling_time_s`, `training_time_s`,
`total_round_time_s` per node; `aggregation_time_s` (per DFL node, or `node_name=agg`
for CFL); `first_to_last_arrival_s` + `straggling_node_id` (CFL aggregator).
`round_accuracy` is the accuracy team's metric and appears when their inference
call-sites are active.

**DFL note:** the harness passes each node `TOTAL_ROUNDS` (= `--rounds`) in its env
file, and a DFL node stops starting rounds after it publishes that round (its last
aggregation still finishes, and the server keeps answering inference). The harness still
decides the run is complete only once all N nodes published at `total_rounds`. Nodes are
not in lockstep, so fast ones finish first and wait. Runs from before this change
(or with `TOTAL_ROUNDS` unset) keep training until killed and can have rows for extra
rounds: filter `round_number <= total_rounds`.

## How completion/failure is decided

- **CFL complete** — aggregator RoundStart reached `total_rounds` AND ≥ `min_params`
  submodels exist at that round (RoundStart alone only means the last round *started*).
- **DFL complete** — all N nodes published a submodel at `total_rounds` (unanimity).
- **FAILED_PROCESS_DEATH** — a server's Popen exited mid-run.
- **FAILED_TIMEOUT / FAILED_STALL** — wall clock (`--completion-timeout`, default
  1800s) or no ledger progress (`--no-progress-timeout`, default 300s).
- Failures still write a partial `results.csv`, then the run is retried once after a
  full infra rebuild (`--no-retry` disables). A second failure is recorded and the
  suite moves on.

## Backends

`host_profile.INFRA_BACKEND` selects the Docker stack:

- **`anylog`** (primary, validated) — drives the AnyLog-co/docker-compose Makefile,
  host networking, needs `ANYLOG_LICENSE`. Targets the compose repo's `pre-develop`
  branch, where each node is one `docker-makefiles/<type>/node_configs.env` started with
  `make up ANYLOG_TYPE=<type>`. The harness generates `edgefl-master` and
  `edgefl-operator<i>` (container names `master` / `operator<i>`) from the committed
  `anylog-master` and `anylog-operator1` configs, so edit those templates (or
  `_master_values` / `_operator_values` in `infra_anylog.py`) to change settings for
  every node; edits to the generated dirs are overwritten on each `infra-up`.
  `DB_TYPE` in `anylog-operator1/node_configs.env` is inherited by all operators; with
  `sqlite` the harness skips the Postgres shard containers (`infra-down` still stops
  any left over from an earlier psql setup). Switching `DB_TYPE` needs
  `infra-down --volumes` first. The master is always sqlite. **MNIST needs `psql` for
  the operators**: on sqlite the seed fails (AnyLog turns the long `image` text into an
  unquoted `.blob` token the INSERT can't parse, seen on both the `ucsc-arm` and
  `2.1.2610` images), so set `OPERATOR_DB_TYPE = "psql"` in `host_profile.py`.
  Every operator gets its **own CLUSTER_NAME** — operators sharing a cluster
  replicate each other's data, which silently breaks per-Node shard isolation (the
  committed operator2 demo config shares a cluster for HA; don't copy that pattern).
- **`edgelake`** (open-source fallback, NOT fully working) — brings up containers and
  the master ledger fine, but the EdgeLake image's one-shot deployment script fails to
  self-configure operators (no DBMS connect, no Operator process; its policy push
  races container networking at boot and never retries). Known gap left for a future
  pass — see "Handoff" below. Config knobs for it (`DOCKER_INTERNAL_HOST`) are already
  plumbed.

## Troubleshooting

| symptom | likely cause |
|---|---|
| master up but no processes / operators can't sync | expired `ANYLOG_LICENSE` |
| `connection refused` to any 32X49 port | Docker Desktop host networking disabled |
| operator has no `mnist_fl` in `get databases` | Postgres shard not up, or wrong `DB_PORT` in its generated config |
| seed succeeds but `select count(*)` shows 0 | rows sit in partitions — query with `destination: network`, or check `get rows count where dbms = mnist_fl` (par_ tables) |
| `operatorN has no 'mydb' database` / node `Error fetching datasets: 'Query'` | operators were started for a different dataset than the one passed to `seed`/`run`. `infra-down --volumes`, then `infra-up --dataset <same>` |
| seed prints `Errno 49 Can't assign requested address` | local ports exhausted: the AnyLog REST server closes every connection and macOS holds each port ~30 s. The MedMNIST publisher paces itself at 400 rows/s now; re-run `seed` |
| DFL logs show `ledger shows 0 submodels` / rounds take minutes / master has fewer policies than the operators | each node advertises its auto-detected public IP and the master pushes ledger updates there. When that address is unreachable from Docker (home networks without NAT hairpin) every push hangs and the master's TCP threads block. The harness sets `NIC_TYPE=""` and `POLICY_BIND=true` so nodes advertise `OVERLAY_IP` (127.0.0.1). Check `get connections` on a node: the TCP internal address should be 127.0.0.1, and `docker exec master` should reach it. Needs a fresh `infra-up` |
| `FAILED_SETUP: EdgeLake not ready` from `run` | bring infra up first: `python -m harness infra-up --nodes N` |
| run completes but CSV is thin | results settle-polling capped out; rerun collection manually via `harness.results.collect_run_csv` |
| operators sit at Operator `Not declared`; `get error log` shows `Failed to retrieve date and time ... '-$START_DATEd'` | each container clones AnyLog's `deployment-scripts` on first boot (branch `os-dev` under roy-local), and its `set_params.al` mishandled `START_DATE`. The harness comments `START_DATE` out of the generated operator configs. If you start operators by hand, remove `START_DATE=30` from the node's `node_configs.env`. |
| an operator shows `Cluster Member: False` / duplicate-IP errors in `get error log` | stale duplicate `cluster-operator*` policies accumulated on the blockchain from repeated container restarts over time (AnyLog's own declare-policy step isn't idempotent). No in-place fix — `infra-down --volumes` + fresh `infra-up` clears it. Don't leave the stack running unattended for weeks; tear it down between sessions. |

Useful direct probes (any node, REST):

```bash
curl -s http://127.0.0.1:32149 -H "User-Agent: AnyLog/1.23" -H "command: get processes"
curl -s http://127.0.0.1:32149 -H "User-Agent: AnyLog/1.23" -H "command: get databases"
curl -s http://127.0.0.1:32049 -H "User-Agent: AnyLog/1.23" -H "command: blockchain get <run_id>"
```

## Handoff — what's left (deliberately)

- **Hybrid runs** — config, env rendering, and completion predicate exist
  (`--mode hybrid --hybrid-centralized K`) but have never been executed. Known caveat:
  which RoundStart a listener picks up each round is nondeterministic when both cohorts
  are publishing one.
- **Tier 30 validation** — the machinery is tier-agnostic (ports/configs derive from
  the node index; tier-30 port math is collision-checked). Tiers 5, 10, and 15 have
  all run CFL+DFL clean on real hardware (Aug 2026); 30 is the plan's stretch tier,
  unvalidated. Watch RAM: each node_server loads TensorFlow.
- **EdgeLake backend** — see gap above. Options: drive operator config explicitly over
  REST (`connect dbms` + cluster/operator policies + `run operator`), or retry the
  image's deployment script once networking is up.
- **Plotting** — out of scope by decision; CSVs are long-format so a pandas/matplotlib
  layer can read past suites without re-running.
- **More datasets** — `datasets.py` has `mnist` and `medmnist` (BloodMNIST: scalar rows
  in AnyLog, PNGs on disk, so it runs on sqlite operators; MNIST needs `psql`). Pick one
  with `--dataset`; the profile also sets the operators' `DEFAULT_DBMS`, the handler's
  extra env, and how many rounds `seed` inserts. Other handlers
  (`chest_xrays_bbox`, `winniio`) already exist in the platform. Adding one is small: a
  new `DatasetProfile` entry (module name/file, logical db, train/test table names, extra
  env) plus a `seed.py` entry pointing at that dataset's insertion script.
  One wrinkle: `winniio_db_script.py` writes straight to Postgres with raw SQL rather
  than through AnyLog's REST insert like `store_data.py`/`chest_xrays_bbox_db_script.py`
  do, so wiring in Winniio specifically needs a slightly different `seed_operator` path,
  not just a registry line. chest_xrays_bbox would be the easier first addition — same
  REST-insert pattern as MNIST.
- **Failure thresholds as Config knobs, multi-person distributed runs** — not built yet.
