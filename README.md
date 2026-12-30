# rookvpn-leak-test

A small bash script that shows the public IP address your terminal goes online with, so you can see whether scripts, containers and CI jobs really use your VPN.

The full leak test (IP, DNS, IPv6 and WebRTC) has to run in the browser that uses the VPN: **https://rookvpn.com/check/**. It is free, needs no account and works with any VPN.

## Use

```bash
chmod +x leak-test.sh
./leak-test.sh
```

Needs `bash` and `curl`; with `jq` the answer is easier to read.

1. Run it with the VPN off and note the address.
2. Turn the VPN on and run it again. The address should now be the VPN server's.

## How the browser tests work

| Test | What happens |
|------|--------------|
| Address | The server reads where your request comes from. ipify.org is asked once over IPv4 and once over IPv6. |
| WebRTC | The browser opens an `RTCPeerConnection` with Google's public STUN servers. Every address in the ICE candidates is listed. A public address that websites don't already see is a leak. |
| IPv6 | If IPv4 and IPv6 leave through different providers, IPv6 goes around the VPN. |
| DNS | The browser opens an address at `edns.ip-api.com`, which reports the DNS server that came to look it up. If it belongs neither to your VPN's network nor to a known public DNS service, you are asked to check it. |

Provider names come from address tables on our own server, and from a public lookup service when an address is missing there.

## What it can't see

- Other apps that go around the VPN (split tunnelling). It tests one browser at one moment.
- A leak that only happens while the VPN reconnects.
- A second DNS server. It shows the one that answered.
- What a VPN company writes down about you. No test can see that.

## More

- [WebRTC leak test](https://rookvpn.com/check/vpn-leak-test/webrtc), [DNS leak test](https://rookvpn.com/check/vpn-leak-test/dns), [IPv6 leak test](https://rookvpn.com/check/vpn-leak-test/ipv6)
- [VPN leak testing guide](https://rookvpn.com/docs/vpn-leak-testing-guide)

Made by [RookVPN](https://rookvpn.com), a small VPN company. MIT license, see [LICENSE](LICENSE).
