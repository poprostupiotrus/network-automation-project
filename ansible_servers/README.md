# ansible_servers

Automatyzacja serwerów Linux (`srv-01`, `srv-02`) i kontenerów Docker tworzących infrastrukturę usługową labu.

Serwery są punktem docelowym dla ruchu z sieci Cisco: DHCP, NTP, syslog, DNS, RADIUS oraz portal HTTP.

---

## Hosty i usługi

| Host | Adres | Usługi |
|---|---|---|
| `srv-01` | `192.168.20.2` | DHCP (Kea), NTP (Chrony), syslog (rsyslog) |
| `srv-02` | `192.168.20.3` | DNS (CoreDNS), RADIUS (FreeRADIUS), portal (nginx) |

Dostęp SSH:

```text
srv-01 → ~/.ssh/srv-01_id_ed25519
srv-02 → ~/.ssh/srv-02_id_ed25519
```

Użytkownik SSH: `ansible`.

---

## Kolejność w `site.yml`

| Nr | Playbook | Co robi |
|---|---|---|
| 1 | `docker_hosts.yml` | instalacja Docker Engine i Compose v2, katalog `/opt/lab` |
| 2 | `service_radius.yml` | FreeRADIUS + EAP + użytkownicy |
| 3 | `service_dns.yml` | CoreDNS i rekordy `company.local` |
| 4 | `server_dns_client.yml` | `/etc/resolv.conf` na serwerach |
| 5 | `service_dhcp.yml` | Kea DHCP i pule adresów |
| 6 | `service_ntp.yml` | Chrony jako serwer NTP |
| 7 | `service_syslog.yml` | rsyslog collector i pliki per-device |
| 8 | `service_user_portal.yml` | nginx z prostą stroną dla pracowników |

---

## Usługi Docker

| Usługa | Obraz | Porty | Host |
|---|---|---|---|
| FreeRADIUS | `freeradius/freeradius-server:3.2.10-alpine` | UDP 1812/1813 | `srv-02` |
| CoreDNS | `coredns/coredns:1.15.0` | TCP/UDP 53 | `srv-02` |
| Kea DHCP | `jonasal/kea-dhcp4:3.3.3-alpine` | UDP 67 | `srv-01` |
| Chrony | usługa systemowa | UDP 123 | `srv-01` |
| rsyslog | `rsyslog/rsyslog-collector:2026-10` | UDP/TCP 514 | `srv-01` |
| nginx | `nginx:1.30.8-alpine` | TCP 80 | `srv-02` |

Wszystkie obrazy są przypięte do konkretnej wersji.

---

## DNS

Domena: `company.local`.

Rekordy obsługiwane lokalnie przez CoreDNS (`/opt/lab/dns/config/company.local.hosts`):

| Nazwa | Adres |
|---|---|
| `srv-01.company.local` | `192.168.20.2` |
| `srv-02.company.local` | `192.168.20.3` |
| `dhcp.company.local` | alias `srv-01` |
| `ntp.company.local` | alias `srv-01` |
| `dns.company.local` | alias `srv-02` |
| `radius.company.local` | alias `srv-02` |
| `portal.company.local` | alias `srv-02` |
| `hq-dist-01.company.local` | `192.168.16.1` |
| `hq-dist-02.company.local` | `192.168.17.1` |
| `hq-dist-03.company.local` | `192.168.18.1` |
| `hq-dist-04.company.local` | `192.168.19.1` |
| `hq-core-01.company.local` | `10.1.1.1` |
| `hq-core-02.company.local` | `10.1.1.2` |
| `hq-edge-01.company.local` | `10.0.0.1` |

Zapytania spoza domeny lokalnej są forwardowane do `8.8.8.8` i `8.8.4.4`.

### Ważna poprawka szablonu

`roles/docker_dns/templates/company.local.hosts.j2` używa jawnego `{{ '\n' }}` na końcu każdego rekordu.

Wynika to z tego, że Ansible renderuje Jinja z `trim_blocks=True` — bez tego wszystkie rekordy lądowały w jednej linii i CoreDNS nie czytał pliku poprawnie.

---

## DNS client na serwerach

`/etc/resolv.conf` jest ustawiany bezpośrednio, bez `systemd-resolved`:

```text
search company.local
nameserver 192.168.20.3
nameserver 8.8.8.8
nameserver 8.8.4.4
```

---

## DHCP

Kea DHCP działa w `network_mode: host` na `srv-01`.

Klientom rozdawane jest:

- `domain-name company.local`,
- `domain-name-servers 192.168.20.3` — tylko lokalny DNS,
- lease: `600 s` / max `7200 s`.

Pule adresów (zakres `.10`–`.200` w każdej podsieci):

| Dystrybucja | VLAN | Podsieć | Gateway |
|---|---|---|---|
| `hq-dist-02` | USERS | `192.168.21.0/24` | `192.168.21.1` |
| `hq-dist-02` | GUEST | `192.168.22.0/24` | `192.168.22.1` |
| `hq-dist-02` | IT_ADMIN | `192.168.23.0/24` | `192.168.23.1` |
| `hq-dist-03` | USERS | `192.168.24.0/24` | `192.168.24.1` |
| `hq-dist-03` | GUEST | `192.168.25.0/24` | `192.168.25.1` |
| `hq-dist-03` | IT_ADMIN | `192.168.26.0/24` | `192.168.26.1` |
| `hq-dist-04` | USERS | `192.168.27.0/24` | `192.168.27.1` |
| `hq-dist-04` | GUEST | `192.168.28.0/24` | `192.168.28.1` |
| `hq-dist-04` | IT_ADMIN | `192.168.29.0/24` | `192.168.29.1` |

---

## RADIUS

FreeRADIUS działa na `srv-02`, EAP: PEAP/MSCHAPv2.

Użytkownicy:

| Użytkownik | VLAN wynikowy |
|---|---|
| `admin` | `30` |
| `user` | `10` |

Hasła i klucz RADIUS znajdują się wyłącznie w zaszyfrowanym `inventory/group_vars/all/vault.yml`.

Konfiguracja klientów RADIUS po stronie switchy jest w projekcie `ansible_network`.

---

## Syslog

Collector działa na `srv-01` w `network_mode: host`, nasłuchuje UDP/TCP `514`.

Pliki logów:

```text
/opt/lab/syslog/logs/all.log
/opt/lab/syslog/logs/network/<nazwa-urządzenia>.log
```

Nazwy plików są generowane z **nazwy hosta**, nie z adresu IP. Odpowiada za to mapa `IP → hostname` w `roles/docker_syslog/defaults/main.yml` oraz szablon `hostname_by_ip.json.j2`.

Dzięki temu logi z ACL wyglądają np. tak:

```text
/opt/lab/syslog/logs/network/hq-dist-02.log
```

---

## Portal pracowniczy

nginx na `srv-02`, dostępny pod:

```text
http://portal.company.local
```

Strona jest celowo prosta — bez nazw i numerów VLAN-ów oraz bez informacji o topologii wewnętrznej.

Plik strony:

```text
roles/docker_user_portal/files/index.html
```

ACL po stronie sieci zezwala na `tcp/80` tylko dla VLAN-u USERS; GUEST nie ma dostępu do portalu.

Zmienna `docker_user_portal_port` w `defaults/main.yml` pozwala zmienić port, jeśli trzeba go nadpisać.

---

## Sekrety

Wszystkie hasła i klucze są zaszyfrowane w:

```text
inventory/group_vars/all/vault.yml
```

W repozytorium nie ma plaintextowych sekretów w plikach `*.yml`, `*.j2` ani `*.cfg`.

---

## Uruchamianie

Całość:

```bash
cd ansible_servers
ansible-playbook --ask-vault-pass site.yml
```

Pojedyncze usługi:

```bash
ansible-playbook --ask-vault-pass playbooks/service_dns.yml
ansible-playbook --ask-vault-pass playbooks/service_user_portal.yml
ansible-playbook --ask-vault-pass playbooks/service_syslog.yml
```

Walidacja:

```bash
ansible-playbook --syntax-check site.yml
```

---

## Weryfikacja

```bash
dig @192.168.20.3 portal.company.local
nslookup company.local 192.168.20.3
curl http://portal.company.local

docker ps --format '{{.Names}}\t{{.Image}}\t{{.Ports}}'

cat /etc/resolv.conf
tail -f /opt/lab/syslog/logs/network/hq-dist-02.log
tail -f /opt/lab/syslog/logs/all.log
```
