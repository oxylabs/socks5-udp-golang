# Oxylabs SOCKS5 UDP examples

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=socks5-udp-golang&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=socks5-udp-golang&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=socks5-udp-golang&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=socks5-udp-golang&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What is SOCKS5 UDP?](#what-is-socks5-udp)
- [Usage](#usage)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is SOCKS5 UDP?

SOCKS5 forwards TCP streams by opening a connection through the proxy. UDP has no stream to forward, so it uses a separate mechanism: the client sends a `UDP ASSOCIATE` command over a TCP control connection, the proxy returns the address of a UDP relay, and each datagram goes to that relay wrapped in a SOCKS5 header that names the real target. The control connection is held open for as long as the association should live.

That is how DNS queries, QUIC and HTTP/3, WebRTC and similar protocols can be proxied. Go's standard library does not expose `UDP ASSOCIATE`, so the association is built by hand — which is what this example is for.

It sends a datagram through the Oxylabs SOCKS UDP entry point, `socks.pr.oxylabs.io:7777`, to a target of your choosing and prints the reply.

## Usage

This is an example of using the SOCKS5 UDP protocol with Oxylabs and Go.

You can modify `main.go` constants for default values to run without params 

```go
const defaultProxyURL = "socks.pr.oxylabs.io:7777"
const defaultProxyUsername = "customer-USERNAME"
const defaultProxyPassword = "PASSWORD"
const defaultTarget = "TARGET:PORT"
const defaultContent = "Hello UDP"
```

or build and run it as is by providing auth and target paramters:

```
  -c string
        content to send to target (default "Hello UDP")
  -p string
        proxy password (default "PASSWORD")
  -proxy string
        proxy URL (hostname:port (default "socks.pr.oxylabs.io:7777")
  -t string
        target (hostname:port) (default "TARGET:PORT")
  -u string
        proxy username (default "customer-USERNAME")
```

## Practical use cases

| Use case | What the example shows |
| --- | --- |
| Checking UDP connectivity | A single datagram sent through the proxy, and the reply |
| Configuring defaults | The `const` block in `main.go` for running without flags |
| Authenticating | `-u` and `-p` with your proxy username and password |
| Choosing the entry point | `-proxy`, defaulting to `socks.pr.oxylabs.io:7777` |
| Targeting a listener | `-t` as `hostname:port` |
| Sending your own payload | `-c` with arbitrary datagram content |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS, SOCKS5 over TCP and UDP, and HTTP/3 over MASQUE, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.95% success rate on residential traffic, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What do I need to build it?

A Go toolchain. Clone the repository and `go build` in its directory; there are no external dependencies to fetch first.

### Which entry point handles UDP?

`socks.pr.oxylabs.io:7777` — a dedicated SOCKS UDP entry point. Standard web requests over SOCKS TCP use `socks5h://pr.oxylabs.io:7777` instead.

### What is the difference between `socks5` and `socks5h`?

`socks5h` sends the hostname to the proxy and lets the exit node resolve it; `socks5` resolves it on your side and sends an IP. For proxying you almost always want `socks5h`.

### Can I select a country with SOCKS5?

Not with a country-specific entry point — SOCKS5 does not support them. Use the username-based location parameters instead, for example `customer-USERNAME-cc-FR`.

### Are there restricted targets?

Google is a restricted target over UDP connections. The [documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=socks5-udp-golang&groupid=877) lists the current restrictions.

## Learn more

- [socks5-udp-python](https://github.com/oxylabs/socks5-udp-python) — the same example in Python
- [gohttp3viaSOCKS5UDP](https://github.com/oxylabs/gohttp3viasocks5udp) — HTTP/3 over the same association, in Go
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=socks5-udp-golang&groupid=877) — the pool behind these entry points
- [Protocols documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/protocols?utm_source=github&utm_medium=referral&utm_content=socks5-udp-golang&groupid=877) — HTTP, HTTPS, SOCKS5 over TCP and UDP, and MASQUE
- [Session control](https://developers.oxylabs.io/products/proxies/residential-proxies/session-control?utm_source=github&utm_medium=referral&utm_content=socks5-udp-golang&groupid=877) — sticky sessions and rotation
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=socks5-udp-golang&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=socks5-udp-golang&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
