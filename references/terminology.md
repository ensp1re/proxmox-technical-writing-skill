# Terminology and Word Choice

## Pick one term and keep it

Switching between synonyms makes the reader ask whether you have introduced a
new concept. Name the alternatives once, on first use, so people searching for
the other term still land on the page.

> A USB flash drive (USB stick) is the recommended way to install Proxmox VE.

| Instead of | Use |
| --- | --- |
| mainboard, main board | motherboard |
| USB stick, usb drive, flash drive, thumb drive | USB flash drive |
| Web UI, WebUI, webinterface | web interface, GUI, or web UI |

## Product and vendor names

Getting a vendor's name wrong undermines the whole page. Copy these exactly.

| Wrong | Right |
| --- | --- |
| ProxMox | Proxmox |
| Proxmox 3.4 | Proxmox VE 3.4 — "Proxmox" alone is the company, not a product |
| HOWTO | a how-to, or a how-to guide |
| html | HTML |
| openvz | OpenVZ |
| centos | CentOS |
| ceph | Ceph |
| VMWARE, VMWare | VMware |
| the Web | the web |
| webUI | web interface, web UI, web-based user interface, or GUI |
| life cycle | lifecycle — the usual spelling in an IT context |

Full product names:

- Proxmox Server Solutions GmbH — the company
- Proxmox VE, or Proxmox Virtual Environment
- Proxmox Mail Gateway
- Proxmox Backup Server

Ceph components: Ceph Filesystem, Ceph Object Storage, Ceph Block Devices, Ceph
Storage Cluster.

## Abbreviations with restrictions

**PVE, PMG, PBS.** In formal, public, or marketing text, always write Proxmox VE
or Proxmox Virtual Environment, Proxmox Mail Gateway, and Proxmox Backup Server.
Never shorten a product to "Proxmox" alone. "Proxmox" is the brand and the
company name, so it cannot identify which product you mean.

**VM.** Use the abbreviation when you refer to a UI item in a Proxmox product,
and elsewhere once the concept is established. Do not use it in an introductory
paragraph that is explaining virtual machines, for example one covering QEMU and
KVM.

**CT.** Use it only when referring to a UI item. Everywhere else, write
"container".

**Guest.** When a statement covers both virtual machines and containers, write
"guest" or "virtual guest" rather than listing both.

## Avoid slang, jargon, and idioms

If a more familiar term exists, use it. Write "symbol" instead of "glyph".
Idioms are the worst offender for an audience of non-native speakers, because
they cannot be decoded from the individual words.

## Contractions

Common contractions read naturally and are fine: it's, you're, that's, don't.

Do not contract a verb onto a noun.

- Bad: Proxmox's the leading open-source virtualization company.
- Good: Proxmox is the leading open-source virtualization company.

## "a" or "an"

The choice follows sound, not spelling. Use "an" before a vowel sound and "a"
before a consonant sound.

- a chair, an apple, a truck, an orange, a castle, an opera
- a Media Gateway Controller, but an MGC — "M" is pronounced "em", a vowel sound
- a historical — "an historical" is archaic and wrong in US English
- an hour — the "h" is silent
- a European, a university, a unit — "u" here sounds like "you", a consonant

The indefinite article introduces something for the first time.

> An MGC is a Media Gateway Controller. The MGC controls all activity on an IP
> phone network.

## "data" is singular

"Data" works as both singular and plural. The plural is more formal, but Proxmox
documentation treats it as singular for consistency with existing pages. Write
"the data is stored", not "the data are stored".

Background: https://www.merriam-webster.com/dictionary/data

## Gender

Use "they", "them", and "their" instead of "he or she" and its variants. If the
sentence turns awkward, drop the pronoun or rewrite it as a second-person
imperative.
