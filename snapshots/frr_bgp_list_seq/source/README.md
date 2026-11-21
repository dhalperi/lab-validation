# frr_bgp_list_seq

Tests how FRR orders the entries of `bgp community-list` and
`bgp as-path access-list` by sequence number (batfish/batfish#10472).
FRR 10.7.1 writes every entry of these lists with `seq <n>` in its
running config, so Batfish must parse `seq` to define the lists at all.

## Topology

Two containerlab `frr` nodes (FRR 10.7.1) in eBGP.

| Node | AS    | lo            | eth1        |
| ---- | ----- | ------------- | ----------- |
| r1   | 65001 | 10.255.0.1/32 | 10.0.0.0/31 |
| r2   | 65002 | 10.255.0.2/32 | 10.0.0.1/31 |

r1 redistributes eleven static prefixes, 10.1.N.0/24. It tags N = 11-15
and 21-23 with community 65001:N and prepends AS 651N to N = 31-33.
r2's inbound route-map `FROM-R1` permits a route that the standard list
`CL-STD`, the expanded list `CL-EXP` or the as-path list `AP` permits,
and denies the rest.

`configs/<node>.conf` are the startup `frr.conf` files. r2's lists are
written out of order on purpose. The snapshot's
`configs/<node>/<node>.cfg` wrap the collected running config in the
Cumulus concatenated format, the only form in which Batfish reads FRR
outside SONiC.

## Results

FRR sorts entries by seq, gives an entry without seq the next multiple
of 5 above the highest seq so far, and replaces an entry whose seq
repeats. It drops a new entry that has the same action and match as an
existing entry, even when the new entry repeats another entry's seq.
After `seq 4294967295`, an entry without seq also gets 4294967295 and
replaces that entry. r2's running config shows the result, and its
routing table shows the effect:

| Prefix       | Decided by                                            | r2      |
| ------------ | ----------------------------------------------------- | ------- |
| 10.1.11.0/24 | CL-STD seq 10 deny, written after seq 20 permit       | denied  |
| 10.1.12.0/24 | CL-STD seq 30 permit replaced seq 30 deny             | learned |
| 10.1.13.0/24 | CL-STD entry without seq took 35, before 40           | learned |
| 10.1.14.0/24 | CL-STD seq 50 permit                                  | learned |
| 10.1.15.0/24 | CL-STD seq 60 kept; a duplicate of seq 50 was dropped | learned |
| 10.1.21.0/24 | CL-EXP entry without seq replaced seq 4294967295      | learned |
| 10.1.22.0/24 | CL-EXP seq 25 permit                                  | learned |
| 10.1.23.0/24 | CL-EXP seq 15 deny, written after seq 20 permit       | denied  |
| 10.1.31.0/24 | AP seq 10 deny, written after seq 20 permit           | denied  |
| 10.1.32.0/24 | AP seq 30 permit replaced seq 30 deny                 | learned |
| 10.1.33.0/24 | AP entry without seq took 35, before 40               | learned |

`checks.yaml` verifies the learned routes on the running lab.

Batfish parses the running config, where FRR has already resolved the
order. Before batfish/batfish#10472 Batfish did not recognize the `seq`
lines, the three lists were undefined, and r2 learned none of the
routes.

The as-path regexes are anchored with `$` rather than written with
`_`: Batfish does not translate `_` in FRR as-path access-lists, so
`_65132_` matches nothing in Batfish.

Interface properties are sickbayed for the loopback bandwidth mismatch
in batfish/lab-validation#43. FRR 10's `local` routes are excluded by
`FrrValidator` (batfish/lab-validation#248).

## Build

```bash
# On the EC2 host:
PYTHONPATH=src python3 -m lab_builder deploy topology.clab.yml
PYTHONPATH=src python3 -m lab_builder health-check topology.clab.yml
PYTHONPATH=src python3 -m lab_builder validate topology.clab.yml --checks checks.yaml
PYTHONPATH=src python3 -m lab_builder collect topology.clab.yml --output-dir collected
PYTHONPATH=src python3 -m lab_builder build-snapshot topology.clab.yml \
  --name frr_bgp_list_seq --collected-dir collected --snapshots-dir snapshots
```
