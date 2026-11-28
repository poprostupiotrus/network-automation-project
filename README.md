# Laboratorium Ansible — RADIUS/802.1X, Docker, Cisco i ACL

Projekt demonstracyjny do CV: hybrydowe środowisko sieciowo-serwerowe, w którym urządzenia Cisco i serwery Linux są konfigurowane z Ansible.

Celem labu jest pokazanie:

- uwierzytelniania końcowych stacji kablowych przez **RADIUS + 802.1X**,
- infrastruktury usługowej opartej o **Docker** (DNS, DHCP, NTP, syslog, RADIUS, portal WWW),
- segmentacji ruchu użytkowników i gości za pomocą **ACL na warstwie dystrybucji**,
- podstawowego hardeningu switchy Cisco (STP, DHCP snooping, port-security, BPDU Guard),
- zarządzania sekretami przez **Ansible Vault**.

---

## Z czego skorzystałem

| Warstwa | Technologia / narzędzie |
|---|---|
| Automatyzacja | Ansible, Ansible Vault |
| Sieć | Cisco IOS, `cisco.ios` collection, OSPF, 802.1X, RADIUS, ACL |
| Serwery | Ubuntu Server, Docker Engine, Docker Compose v2 |
| Usługi | FreeRADIUS, CoreDNS, Kea DHCP, Chrony, rsyslog, nginx |
| Dokumentacja | Markdown, Mermaid |

---

## Topologia

> **Miejsce na screen topologii:** wklej plik do `assets/topologia.png`, a poniższe osadzenie zacznie działać.
>
> ![Topologia sieci — do wklejenia](assets/topologia.png)

```mermaid
flowchart TD
    EDGE["hq-edge-01<br/>10.0.0.1"]

    subgraph CORE[Core]
      CORE1["hq-core-01<br/>10.1.1.1"]
      CORE2["hq-core-02<br/>10.1.1.2"]
    end

    subgraph DIST[Distribution]
      D01["hq-dist-01<br/>10.2.1.1<br/>VLAN 40 / 99"]
      D02["hq-dist-02<br/>10.2.1.2<br/>VLAN 10 / 20 / 30 / 99"]
      D03["hq-dist-03<br/>10.2.1.3<br/>VLAN 10 / 20 / 30 / 99"]
      D04["hq-dist-04<br/>10.2.1.4<br/>VLAN 10 / 20 / 30 / 99"]
    end

    subgraph ACCESS[Access]
      A01[hq-sw-acc-01]
      A02[hq-sw-acc-02]
      A03[hq-sw-acc-03]
      A04[hq-sw-acc-04]
      A05[hq-sw-acc-05]
      A06[hq-sw-acc-06]
      ASRV[hq-sw-acc-srv-01]
    end

    subgraph SERVERS[Serwery]
      SRV01["srv-01<br/>192.168.20.2<br/>DHCP / NTP / syslog"]
      SRV02["srv-02<br/>192.168.20.3<br/>DNS / RADIUS / portal :80"]
    end

    EDGE --- CORE1
    EDGE --- CORE2
    CORE1 --- D01
    CORE1 --- D02
    CORE2 --- D03
    CORE2 --- D04
    D02 --- A01
    D02 --- A02
    D03 --- A03
    D03 --- A04
    D04 --- A05
    D04 --- A06
    D01 --- ASRV
    ASRV --- SRV01
    ASRV --- SRV02
```

---

## Adresacja IP

### Infrastruktura L3

| Urządzenie | Adres |
|---|---|
| `hq-edge-01` | `10.0.0.1` |
| `hq-core-01` | `10.1.1.1` |
| `hq-core-02` | `10.1.1.2` |
| `hq-dist-01` | `10.2.1.1` |
| `hq-dist-02` | `10.2.1.2` |
| `hq-dist-03` | `10.2.1.3` |
| `hq-dist-04` | `10.2.1.4` |

### VLAN-y i podsieci użytkownicze

| Dystrybucja | USERS (10) | GUEST (20) | IT_ADMIN (30) | MGMT (99) |
|---|---|---|---|---|
| `hq-dist-02` | `192.168.21.0/24` | `192.168.22.0/24` | `192.168.23.0/24` | `192.168.17.0/24` |
| `hq-dist-03` | `192.168.24.0/24` | `192.168.25.0/24` | `192.168.26.0/24` | `192.168.18.0/24` |
| `hq-dist-04` | `192.168.27.0/24` | `192.168.28.0/24` | `192.168.29.0/24` | `192.168.19.0/24` |
| `hq-dist-01` | — | — | — | `192.168.16.0/24` |

### Serwery

| VLAN | Podsieć | Host | Adres | Usługi |
|---|---|---|---|---|
| 40 | `192.168.20.0/24` | `hq-dist-01` | `192.168.20.1` | SVI |
| 40 | `192.168.20.0/24` | `srv-01` | `192.168.20.2` | DHCP, NTP, syslog |
| 40 | `192.168.20.0/24` | `srv-02` | `192.168.20.3` | DNS, RADIUS, portal HTTP |

### VLAN-y specjalne

| VLAN | Nazwa | Przeznaczenie |
|---|---|---|
| 10 | USERS | pracownicy — uwierzytelnieni przez 802.1X |
| 20 | GUEST | goście |
| 30 | IT_ADMIN | administracja |
| 40 | PROD_SERVERS | serwery Docker |
| 99 | MGMT | zarządzanie urządzeniami |
| 998 | QUARANTINE | porty przed uwierzytelnieniem 802.1X |
| 999 | NATIVE | native VLAN na trunkach |

---

## Co zostało skonfigurowane

### Sieć — `ansible_network`

- VLAN-y na switchach access i distribution,
- SVI oraz OSPF area `0`,
- DHCP relay z SVI użytkowniczych na `192.168.20.2`,
- DHCP snooping i `trust` na uplinkach,
- root bridge + root guard dla STP,
- port-security i BPDU Guard na portach końcowych,
- RADIUS/802.1X tylko na switchach access warstwy użytkowniczej,
- VLAN `998 QUARANTINE` dla portów przed autoryzacją,
- brak MAB — tylko username/password,
- NTP `192.168.20.2` i DNS `192.168.20.3` na wszystkich urządzeniach Cisco,
- syslog `192.168.20.2` z `origin-id hostname`,
- wymuszenie logowania terminalowego z lokalnym AAA (CLI **nie** uwierzytelnia się RADIUS-em),
- ACL na `hq-dist-02/03/04`:
  - `Vlan10` → USERS: DHCP, DNS, portal `:80`, internet, blokada sieci wewnętrznej,
  - `Vlan20` → GUEST: DHCP, DNS, internet, blokada portalu i sieci wewnętrznej,
- zapis konfiguracji na końcu (`write memory`).

### Serwery — `ansible_servers`

- Docker i Docker Compose na `srv-01` i `srv-02`,
- FreeRADIUS `3.2.10-alpine` z PEAP/MSCHAPv2,
- CoreDNS `1.15.0` z domeną `company.local`,
- Kea DHCP `3.3.3-alpine` z 9 pulami dla VLAN użytkowniczych,
- Chrony jako NTP,
- rsyslog collector z plikami per-device wg **nazwy hosta**, nie IP,
- nginx jako prosty portal pracowniczy pod `http://portal.company.local`,
- DNS client bezpośrednio w `/etc/resolv.conf`: `192.168.20.3` + fallback `8.8.8.8`, `8.8.4.4`,
- sekrety wyłącznie w zaszyfrowanych `vault.yml`.

---

## Konfiguracja początkowa wykonana ręcznie

Ansible przejął zarządzanie dopiero po wstępnym bootstrapie. Ręcznie ustawione zostało:

- adresy IP interfejsów L3: `10.0.0.1`, `10.1.1.x`, `10.2.1.x`,
- SVI `Vlan99` i adresy management,
- lokalne konta uprzywilejowane na urządzeniach,
- `enable secret` oraz SSH,
- minimalne uplink/trunki potrzebne do tego, żeby Ansible w ogóle miał łączność.

Ansible **nie tworzy kont `username`** — musiały istnieć wcześniej.

---

## Uruchamianie

Wszystkie komendy wykonuje użytkownik.

### Serwery

```bash
cd ansible_servers
ansible-playbook --ask-vault-pass site.yml
```

### Sieć

```bash
cd ansible_network
ansible-playbook --ask-vault-pass site.yml
```

Pojedyncze usługi można uruchamiać bezpośrednio z `playbooks/`.

---

## Struktura repozytorium

```text
ansible/
├── README.md
├── ansible_network/
│   ├── README.md
│   ├── ansible.cfg
│   ├── inventory/
│   ├── playbooks/
│   ├── roles/
│   └── site.yml
└── ansible_servers/
    ├── README.md
    ├── inventory/
    ├── playbooks/
    ├── roles/
    └── site.yml
```

Szczegóły:

- [`ansible_network/README.md`](ansible_network/README.md)
- [`ansible_servers/README.md`](ansible_servers/README.md)
