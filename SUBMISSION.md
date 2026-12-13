# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `ufw-rules.txt`: the output of `sudo ufw status numbered` for your final rules, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the port scan from the outsider before and after. Which ports were exposed that should never have been?

**Your answer:**

Before:

```text
Scanning 10.77.0.1 from 'outsider' ...
  80/tcp  closed or filtered
  443/tcp  closed or filtered
  2200/tcp  OPEN
  5432/tcp  OPEN
  6379/tcp  OPEN
  8080/tcp  OPEN
  9100/tcp  OPEN
```

After:

```text
Scanning 10.77.0.1 from 'outsider' ...
  80/tcp  closed or filtered
  443/tcp  closed or filtered
  2200/tcp  closed or filtered
  5432/tcp  closed or filtered
  6379/tcp  closed or filtered
  8080/tcp  OPEN
  9100/tcp  closed or filtered
```

Ports 2200, 5432, 6379, and 9100 should never have been exposed to the outsider. Only 8080 should remain public.

### Q2. You enabled the firewall while a connection from the office was open. Did it survive? Could the office open a *new* connection? Explain using the idea of connection state.

**Your answer:**

Yes. The existing office connection to port 2200 survived because UFW is stateful and allowed the already-established connection to continue. The office could also open a new connection to port 2200 because the firewall has an explicit office-only rule:

```text
2200/tcp  ALLOW IN  10.78.0.2
```

New connections are evaluated against the rules, while packets belonging to an established connection are treated as already allowed.

### Q3. Paste the output of `sudo ./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

```text
== The firewall ==
PASS  ufw is active
PASS  default for incoming traffic is deny
== The outsider (the internet) ==
PASS  can open the web port 8080
PASS  cannot reach the admin shell on 2200
PASS  cannot reach PostgreSQL on 5432
PASS  cannot reach Redis on 6379
PASS  cannot reach the metrics on 9100
== The office (trusted network 10.78.0.2) ==
PASS  can open the web port 8080
PASS  can open the admin shell on 2200
PASS  can read the metrics on 9100
PASS  still cannot reach PostgreSQL on 5432
PASS  still cannot reach Redis on 6379
== The server itself ==
PASS  the app on this machine can still reach PostgreSQL via localhost
PASS  the rule for 2200 is limited to the office, not Anywhere
== Your record ==
PASS  ufw-rules.txt shows your rules (8080 and the office address)

ALL CHECKS PASSED (15/15)
```

### Q4. **Tear down.** Paste the output of `sudo ./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

```text
PASS  ufw is disabled
PASS  no ufw rules remain
PASS  network namespace 'outsider' is gone
PASS  network namespace 'office' is gone
PASS  virtual links vh-out and vh-off are gone
PASS  no lab listener process
PASS  /var/lib/clippy-ufw is gone

TEARDOWN VERIFIED (7/7)
```
