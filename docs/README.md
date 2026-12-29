# external-dns-dnsserver-webhook

external-dns-dnsserver-webhook is an [external-dns](https://github.com/kubernetes-sigs/external-dns) webhook provider that configures an in-process DNS server with DNS entries rather than configuring some third party DNS provider. This makes a Kubernetes cluster expose a DNS server that advertises the DNS of its own resources.

- [Deploy](deploy.md): with external-dns's Helm chart, and a Service to expose the DNS server.
- [Flags](#flags): every flag of the webhook.

## Flags

These are the flags of `webhook` in its image, and so their defaults are those of the image.

<!-- webhook --help -->

```
Usage:
  webhook [flags]

Flags:
      --corefile string        Corefile directives to add to the managed server block, replacing the defaults, e.g. forward and cache
  -d, --debug[=true|false]     Print debug logs
      --dns-health-port int    DNS health port (default 8282)
      --dns-metrics-port int   DNS metrics port (default 8181)
      --dns-port string        DNS port (default "53")
      --dns-ready-port int     DNS ready port (default 9153)
  -h, --help[=true|false]      Help for webhook
      --init-hosts string      Initial hosts file
      --metrics-port int       Metrics port (default 8080)
      --port int               Port (default 8888)
  -q, --quiet[=true|false]     Minimize logs
  -v, --verbose count          More verbose logging
      --version[=true|false]   Version for webhook
```

<!-- /webhook --help -->
