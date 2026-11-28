# ansible_network

Automatyzacja urządzeń Cisco: switchów warstwy access, dystrybucji, core oraz routera brzegowego.

Wszystkie konfiguracje sieciowe są definiowane w rolach i playbookach z tego katalogu. Ręczna konfiguracja początkowa była tylko bootstrapem potrzebnym do uzyskania dostępu SSH.

---

## Wymagania wstępne

- Ansible z kolekcją `cisco.ios`,
- hasło do `inventory/group_vars/all/vault.yml`,
- dostęp SSH do urządzeń,
- **istniejące lokalne konto uprzywilejowane** na każdym urządzeniu.

Ansible nie tworzy kont `username`. Przed pierwszym uruchomieniem muszą one być skonfigurowane ręcznie.

Ręcznie ustawione na starcie:

- adresy IP interfejsów L3 (`10.0.0.1`, `10.1.1.x`, `10.2.1.x`),
- SVI `Vlan99` i adresy management,
- SSH, `enable secret`, konto administratora,
- minimalne trunki/uplinki umożliwiające połączenie z Ansible.

---

## Inventory

Grupy w `inventory/hosts`:

| Grupa | Urządzenia |
|---|---|
| `server_access_layer_switches` | `hq-sw-acc-srv-01` |
| `access_layer_switches` | `hq-sw-acc-01` … `hq-sw-acc-06` |
| `server_distribution_switches` | `hq-dist-01` |
| `user_distribution_switches` | `hq-dist-02`, `hq-dist-03`, `hq-dist-04` |
| `distribution_layer_switches` | `hq-dist-01` … `hq-dist-04` |
| `core_layer_switches` | `hq-core-01`, `hq-core-02` |
| `edge_routers` | `hq-edge-01` |

Zmienne globalne:

```yaml
ansible_connection: ansible.netcommon.network_cli
ansible_network_os: cisco.ios.ios
ansible_user: admin
ansible_password: "{{ vault_device_password }}"
```

Sekrety są w `inventory/group_vars/all/vault.yml`.

---

## Kolejność w `site.yml`

| Nr | Playbook | Co konfiguruje |
|---|---|---|
| 1 | `cisco_motd.yml` | banner MOTD |
| 2 | `cisco_vlans_access_layer_switches.yml` | VLAN-y na switchach access |
| 3 | `cisco_vlans_server_access_layer_switches.yml` | VLAN-y na access serwerowym |
| 4 | `cisco_vlans_user_distribution_switches.yml` | VLAN-y 10/20/30/99/999 na dystrybucji użytkowniczej |
| 5 | `cisco_vlans_server_distribution_switches.yml` | VLAN-y 40/99/999 na dystrybucji serwerowej |
| 6 | `cisco_svi_user_distribution_switches.yml` | SVI użytkownicze |
| 7 | `cisco_svi_server_distribution_switches.yml` | SVI `Vlan40`, `Vlan99` |
| 8 | `cisco_enable_ospf_on_svi_distribution_switches.yml` | OSPF process `1`, area `0` |
| 9 | `cisco_dhcp_relay_user_distribution_switches.yml` | `ip helper-address 192.168.20.2` |
| 10 | `cisco_dhcp_snooping_access_layer_switches.yml` | DHCP snooping |
| 11 | `cisco_dhcp_relay_trust_all.yml` | `ip dhcp relay information trust-all` |
| 12 | `cisco_root_bridge_distribution_switches.yml` | root bridge dla VLAN |
| 13 | `cisco_root_guard_distribution_switches.yml` | root guard na portach downlink |
| 14 | `cisco_port_security_bpduguard_access_layer_switches.yml` | port-security i BPDU Guard |
| 15 | `cisco_radius_client_access_layer_switches.yml` | RADIUS, AAA dot1x, brak MAB |
| 16 | `cisco_ntp.yml` | NTP `192.168.20.2` |
| 17 | `cisco_dns_client.yml` | DNS `192.168.20.3`, domena `company.local` |
| 18 | `cisco_syslog_client.yml` | syslog `192.168.20.2`, `logging origin-id hostname` |
| 19 | `cisco_terminal_login.yml` | AAA login lokalny, `all:!access_layer_switches` |
| 20 | `cisco_acl_user_distribution_switches.yml` | ACL dla USERS i GUEST |
| 21 | `cisco_save_config.yml` | `write memory` |

---

## RADIUS i 802.1X

Cała konfiguracja RADIUS po stronie sieci jest w jednym miejscu:

```text
playbooks/cisco_radius_client_access_layer_switches.yml
rola: config_radius_client_access_layer_switches
```

Założenia:

- serwer RADIUS: `192.168.20.3`,
- porty: `1812` (auth), `1813` (accounting),
- source-interface: `Vlan99`,
- uwierzytelnianie końcowych portów wyłącznie **802.1X username/password**,
- **brak MAB** — nie ma uwierzytelniania po adresie MAC,
- porty przed autoryzacją trafiają do `VLAN 998 QUARANTINE`,
- CLI loguje się lokalnie — RADIUS nie jest używany do logowania administratora.

Mapowanie użytkowników RADIUS:

| Użytkownik | VLAN |
|---|---|
| `admin` | `30` (IT_ADMIN) |
| `user` | `10` (USERS) |

Hasła są w zaszyfrowanym `vault.yml` po stronie serwerów.

---

## VLAN-y

| ID | Nazwa | Opis |
|---|---|---|
| 10 | USERS | pracownicy po 802.1X |
| 20 | GUEST | goście |
| 30 | IT_ADMIN | administracja |
| 40 | PROD_SERVERS | serwery |
| 99 | MGMT | zarządzanie urządzeniami |
| 998 | QUARANTINE | porty nieuwierzytelnione |
| 999 | NATIVE | native VLAN trunków |

---

## ACL na dystrybucji

ACL są stosowane **tylko na switchach, do których podłączeni są użytkownicy i goście**:

```text
hq-dist-02 → Vlan10, Vlan20
hq-dist-03 → Vlan10, Vlan20
hq-dist-04 → Vlan10, Vlan20
```

`hq-dist-01`, `Vlan30 (IT_ADMIN)` oraz `Vlan99 (MGMT)` nie są filtrowane ACL-em.

### `ACL_USERS_IN` — `Vlan10`

```text
permit udp any any eq 67
permit udp any host 192.168.20.3 eq 53
permit tcp any host 192.168.20.3 eq 53
permit tcp any host 192.168.20.3 eq 80
deny udp any any eq 53 log
deny tcp any any eq 53 log
deny ip any 192.168.0.0 0.0.255.255 log
deny ip any 10.0.0.0 0.255.255.255 log
deny ip any 172.16.0.0 0.15.255.255 log
permit ip any any
```

### `ACL_GUEST_IN` — `Vlan20`

Identycznie, ale **bez** reguły do portalu `tcp/80`.

| Ruch | USERS | GUEST |
|---|---|---|
| DHCP | tak | tak |
| DNS `192.168.20.3` | tak | tak |
| Portal `192.168.20.3:80` | tak | nie |
| Sieć wewnętrzna RFC1918 | nie + log | nie + log |
| Internet | tak | tak |

Reguły `log` generują wpisy w syslogu na `srv-01`.

---

## Usługi konfiguracji

| Usługa | Adres |
|---|---|
| NTP | `192.168.20.2` |
| DHCP | `192.168.20.2` |
| Syslog | `192.168.20.2` |
| DNS | `192.168.20.3` |
| RADIUS | `192.168.20.3` |
| Portal HTTP | `192.168.20.3:80` |

Domena: `company.local`.

---

## Uruchamianie

Całość:

```bash
cd ansible_network
ansible-playbook --ask-vault-pass site.yml
```

Pojedynczy playbook, np. ACL:

```bash
ansible-playbook --ask-vault-pass playbooks/cisco_acl_user_distribution_switches.yml
```

Sprawdzenie zasięgu i zadań bez podłączania się do urządzeń:

```bash
ansible-playbook --list-hosts playbooks/cisco_acl_user_distribution_switches.yml
ansible-playbook --list-tasks playbooks/cisco_acl_user_distribution_switches.yml
```

Walidacja składni:

```bash
ansible-playbook --syntax-check site.yml
```

---

## Weryfikacja na urządzeniach

```text
show vlan brief
show ip interface brief
show ip ospf neighbor
show ip access-lists
show ip interface Vlan10 | include access group
show ip interface Vlan20 | include access group
show dot1x all summary
show radius statistics
show ntp status
show logging | include %SEC-6-IPACCESSLOG
```

Logi ACL powinny być widoczne w `/opt/lab/syslog/logs/network/<nazwa-urządzenia>.log` na `srv-01`.
