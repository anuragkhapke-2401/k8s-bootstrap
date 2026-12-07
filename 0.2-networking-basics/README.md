# 0.2 Networking Basics

Kubernetes networking (Services, Ingress, DNS, NetworkPolicy) assumes you know these fundamentals.

## What to learn

### IP addresses
IPv4 structure, private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), loopback (`127.0.0.1`), IPv6 overview.

### CIDR and subnets
Read `10.244.0.0/16`: the prefix length, number of hosts, and how to split a network. Kubernetes pod and service CIDRs use this notation.

### Ports
Well-known ports (22 SSH, 80 HTTP, 443 HTTPS, 53 DNS, 6443 Kubernetes API, 2379 etcd), ephemeral ports, what "listening" means.

### TCP vs UDP
Three-way handshake, connection state, reliability vs speed, which protocols use which (DNS uses both).

### DNS
Record types (A, AAAA, CNAME, MX, TXT, NS), resolvers, `/etc/resolv.conf`, search domains, TTL, how a lookup is resolved. Kubernetes uses CoreDNS for in-cluster names.

### HTTP and HTTPS
Methods, status codes (2xx, 3xx, 4xx, 5xx, especially 502/503/504), headers, `Host` header (how Ingress routes), cookies.

### TLS basics
Certificates, certificate authorities, chain of trust, public/private keys, handshake overview, expiry, self-signed certs, mTLS. Kubernetes uses certificates for all component communication.

### Load balancers
L4 vs L7, round robin, health checks, sticky sessions.

### NAT, proxies, firewalls
SNAT/DNAT, forward vs reverse proxy, `iptables` overview (`kube-proxy` uses it), security groups.

### Tools
- `curl` (`-v -I -k -H -X -d --resolve`)
- `dig` / `nslookup`
- `ss -tulpn` / `netstat`
- `ping`, `traceroute`
- `ip addr`, `ip route`
- `tcpdump`, `nc` (netcat)
- `openssl s_client -connect host:443`

## Practice
1. Run `curl -v https://example.com` and identify: DNS resolution, TCP connect, TLS handshake, HTTP request and response.
2. `dig example.com`, `dig +short example.com MX`, `dig @8.8.8.8 example.com`.
3. Run `ss -tulpn` and map each listening port to a process.
4. Start `python3 -m http.server 8080`, then `curl` it, and `nc -zv localhost 8080`.
5. Calculate by hand how many addresses are in `/24`, `/16`, `/20`.
6. Inspect a certificate: `openssl s_client -connect example.com:443 </dev/null | openssl x509 -noout -dates -subject`.

## Checklist
- [ ] Can explain the path of a request from browser to server
- [ ] Can compute the size of a CIDR block
- [ ] Can tell a 502 from a 503 from a 504
- [ ] Can check whether a port is open and who owns it
- [ ] Can check when a certificate expires

## Resources
- *Computer Networking: A Top-Down Approach*
- https://howdns.works
- https://www.practicalnetworking.net
- Julia Evans' networking zines
