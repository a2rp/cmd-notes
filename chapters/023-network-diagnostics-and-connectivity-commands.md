# 023. Network Diagnostics and Connectivity Commands

## Inspect local network configuration

ipconfig displays network adapter settings:

~~~bat
ipconfig
ipconfig /all
~~~

/all includes more details such as physical addresses and DNS configuration. Review output before sharing it publicly; it may disclose internal network names or addresses.

## Test reachability

ping sends diagnostic packets to a host:

~~~bat
ping example.com
ping -n 4 example.com
~~~

The second form requests four echo attempts. A successful response suggests that a route and the target's policy permit replies; failure does not prove the internet is entirely unavailable. Firewalls may block ping while web access still works.

tracert shows the path toward a destination:

~~~bat
tracert example.com
~~~

Some routers do not answer probes, so asterisks are not necessarily proof that the connection is broken.

## Check names and connections

nslookup queries DNS:

~~~bat
nslookup example.com
~~~

netstat lists network connections and listening ports:

~~~bat
netstat -an
~~~

These are diagnostic views, not security verdicts. A listening port may be normal for installed software. Do not expose connection listings without reviewing them for sensitive details.

## Diagnose in order

1. Check that the device is connected to the expected network.
2. Run ipconfig and inspect the active adapter.
3. Test a local gateway only if you know its address.
4. Use nslookup to check name resolution.
5. Use ping or tracert to gather clues, remembering that probes may be blocked.
6. Compare with the actual application that is failing.

Do not change routes, firewall rules, or adapter settings just because one diagnostic command failed. Record the error and understand the network before changing configuration.

## Exercises

1. Which command shows adapter configuration?
2. Does ping failure prove that a website is offline?
3. Which command looks up DNS information?
4. Why might tracert show asterisks?
5. What information can ipconfig /all reveal?

### Answers

1. ipconfig.
2. No. Firewalls or host policies may block echo replies.
3. nslookup.
4. Routers may not respond to probes.
5. Adapter details, addresses, DNS settings, and possibly network-specific identifiers.

## Challenge: Collect a minimal diagnostic snapshot

Save the computer name and basic IP configuration to a practice report, then inspect it locally.

### Sample answer

~~~bat
cd /d "C:\cmd-practice"
(
  hostname
  ipconfig
) > network-check.txt
type network-check.txt
~~~

Keep this file private unless you have checked it for internal addresses and other identifying information.

## References

- [Microsoft Learn: ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)
- [Microsoft Learn: ping](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping)
- [Microsoft Learn: tracert](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tracert)
- [Microsoft Learn: nslookup](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup)
- [Microsoft Learn: netstat](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netstat)