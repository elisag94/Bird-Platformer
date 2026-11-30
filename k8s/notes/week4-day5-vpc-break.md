# Week 4 Day 5 — Prove it, break it, terminate it (30 Nov 2026)

UAT VPC `10.0.0.0/16` (us-east-2). Two `t3.micro` (Amazon Linux 2023), both with SG `bird-uat-sg`
(`sg-059aa357d04f7792a`: SSH 22 from home `/32`, ICMP from `10.0.0.0/16`), key `bird-uat-key`
(private key in `~/.ssh/`, never in the repo).

| Instance | Private IP | Public IP |
|---|---|---|
| bird-platformer-uat-public (ground floor, `10.0.1.0/24`) | 10.0.1.20 | 18.116.38.228 |
| bird-platformer-uat-private (upstairs, `10.0.2.0/24`) | 10.0.2.173 | None |

Read an address left to right: `10.0.` = building (VPC), `.1`/`.2` = floor (subnet), last number = room.

## Symptom → cause → fix

| Symptom | Cause | Fix / lesson |
|---|---|---|
| SSH to public instance works | Public IP + SG allows 22 from home + route table has `0.0.0.0/0 → IGW` | All four pieces needed |
| `ping 10.0.2.173` from the public instance works (0.2 ms) | Same VPC (`local` route); SG allows ICMP from `10.0.0.0/16` | Ping is ICMP, not a port — needs its own SG rule |
| SSH from Mac to `10.0.2.173` → **timed out** | `10.x` is a private range; the internet has no route to it; the private instance has no public IP | Reach it only from inside (or via a bastion/SSM) |
| Deleted `0.0.0.0/0` from the public route table → SSH to the *public* instance **timed out** | The call can come in, but the reply has no route out to the street | "Public" is a property of the **route table**, not the subnet or instance. Fix: `create-route … --gateway-id $IGW_ID` |
| Revoked SG port 22 → SSH **timed out** | SG silently drops traffic not on its list (it never says "no") | Same symptom as above, different cause. Fix: `authorize-security-group-ingress` (new rule ID `sgr-0fe5a2959281c7e69`) |
| Big multi-line paste with `#` comments got scrambled in the terminal | Terminal line-editing mangled the long paste | Paste one command at a time |

**Timeout vs refused:** timeout = dropped somewhere on the way (SG, route, IGW, no public IP).
Refused = reached the instance, but nothing listening on the port.

**Debug order:** 1. security group → 2. route table → 3. internet gateway → 4. public IP → 5. right VPC?
Check 1 and 2 by *reading* config (`describe-security-groups`, `describe-route-tables`), not by retrying.

## Isolation (reasoned, no prod VPC built — Week 5 Day 3 builds it in Terraform)

From UAT, `10.1.x.x` matches only `0.0.0.0/0` → out the IGW → private address, dropped → timeout.
No path between VPCs unless peered, and peering needs non-overlapping CIDRs.

> Kubernetes namespaces: open by default, isolated by policy.
> AWS VPCs: isolated by default, connected by policy.

## Teardown

Both instances terminated same day; `describe-instances` (pending/running/stopped) returned empty.
Kept: `bird-uat-sg` and `bird-uat-key` (free; imported into Terraform in Week 5 Day 2).
