# TPKT protocol introduction

For readers who do not know TPKT yet. It explains the words and the shape of
the protocol that the other documents of `go-tpkt` assume. It does not
replace RFC 1006.

## What it is

TPKT is the smallest useful framing over TCP: four octets that say how long
the next packet is. TCP delivers a stream of octets without boundaries, while
the ISO transport protocol (COTP) sends packets. RFC 1006 (1987) defines TPKT
to put the packets back into the stream, so that ISO applications can run
over TCP/IP. RFC 2126 (1997) builds on it.

You meet TPKT below Siemens S7 communication, below MMS and so IEC 61850, and
below Remote Desktop (RDP). Nobody uses it alone.

`go-tpkt` reads and writes TPKT packets and nothing above them;
[LIMITATIONS.md](LIMITATIONS.md) lists what it leaves out.

## Roles and data model

There are no roles: both sides of a TCP connection send packets of the same
form, at any time. A packet is a header and a payload. The payload is opaque
to TPKT; in practice it is one COTP packet (TPDU).

## On the wire

RFC 1006 assigns TCP port 102. The library opens no connection: it works on
any byte stream you give it.

```text
TCP stream (port 102)
  └─ TPKT     4-octet header with the packet length
       └─ COTP     ISO transport packet
            └─ S7comm, or ISO session and MMS
```

| Octets | Field | Value |
|---|---|---|
| 1 | version | 3 |
| 1 | reserved | 0 |
| 2 | length | whole packet, the header included, most significant octet first |

| Layer | Role | Package |
|---|---|---|
| TPKT | packet boundaries in a stream | `tpkt` (module root) |
| COTP | connection, segmentation | [go-cotp](https://github.com/otfabric/go-cotp) |

The length field has 16 bits, so a packet has at most 65535 octets and its
payload at most 65531.

## A typical exchange

One packet carrying a 7-octet payload has the length 4 + 7 = 11:

```text
03 00 00 0B   xx xx xx xx xx xx xx
└─ header ─┘  └──── payload ─────┘
```

1. The receiver reads four octets and checks the version.
2. It takes the length, subtracts the header, and reads that many octets.
3. It hands the payload up and starts again at step 1.

There is no checksum and no marker to search for. If the two sides disagree
about one length, every later header is read at the wrong place; the only
recovery is to close the connection.

## Terms

| Term | Meaning |
|---|---|
| TPKT | the packet format of RFC 1006, and one packet of it |
| TPDU | transport protocol data unit: one COTP packet, the usual payload |
| COTP | the connection-oriented ISO transport protocol, ITU-T X.224 |
| ITOT | "ISO transport on top of TCP", the name RFC 2126 gives the combination |

## Security

TPKT has none: no authentication, encryption or integrity check. What it
carries is as open as the TCP connection below it. The length comes from the
peer, so a receiver has to bound it before it allocates memory;
[SECURITY.md](SECURITY.md) says how this library does.

## What to read next

- [README.md](README.md): install and a first example
- [LIMITATIONS.md](LIMITATIONS.md): what is not implemented
- [go-cotp's introduction](https://github.com/otfabric/go-cotp/blob/main/PROTOCOL.md): the layer above
- [RFC 1006](https://datatracker.ietf.org/doc/html/rfc1006), free to read
