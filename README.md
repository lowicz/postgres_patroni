# README

## Wprowadzenie
Ten projekt zawiera konfigurację i automatyzację dla klastra PostgreSQL z wykorzystaniem Patroni, HAProxy oraz Etcd. Celem jest zapewnienie wysokiej dostępności i łatwego zarządzania klastrem baz danych.

## Wymagania
- System operacyjny: Linux
- Ansible w wersji 2.9 lub nowszej
- Dostęp do serwerów z uprawnieniami sudo

## Struktura katalogów
- `inventories/` - Pliki inwentaryzacyjne dla środowisk, np. `lab.ini`.
- `playbooks/` - Główne playbooki Ansible.
- `roles/` - Role Ansible dla poszczególnych komponentów:
  - `etcd/` - Konfiguracja Etcd.
  - `haproxy/` - Konfiguracja HAProxy.
  - `postgres/` - Konfiguracja PostgreSQL i Patroni.

## Instrukcja użycia

### 1. Przygotowanie środowiska
1. Zainstaluj wymagane pakiety na maszynie lokalnej:
   ```bash
   sudo apt update && sudo apt install -y ansible
   ```
2. Skonfiguruj dostęp SSH do serwerów w klastrze.

### 2. Edycja plików inwentaryzacyjnych
W katalogu `inventories/` edytuj plik `lab.ini`, aby dostosować adresy IP i nazwy hostów do swojego środowiska.

### 3. Uruchomienie playbooków
1. Zainstaluj i skonfiguruj Etcd:
   ```bash
   ansible-playbook -i inventories/lab.ini playbooks/install.yml --limit etcd
   ```
2. Zainstaluj i skonfiguruj HAProxy:
   ```bash
   ansible-playbook -i inventories/lab.ini playbooks/install.yml --limit haproxy
   ```
3. Zainstaluj i skonfiguruj PostgreSQL oraz Patroni:
   ```bash
   ansible-playbook -i inventories/lab.ini playbooks/install.yml --limit postgres
   ```

### 4. Weryfikacja
1. Sprawdź status usług na każdym węźle:
   ```bash
   systemctl status etcd haproxy patroni
   ```
2. Zweryfikuj, czy HAProxy nasłuchuje na odpowiednich portach:
   ```bash
   ss -tuln | grep 5432
   ```
3. Zweryfikuj, czy klaster PostgreSQL działa poprawnie:
   ```bash
   patronictl list
   ```

## Rozwiązywanie problemów
- Jeśli HAProxy nie może związać się z portami, upewnij się, że ma odpowiednie uprawnienia (np. `CAP_NET_BIND_SERVICE`).
- Jeśli VIP nie jest przypisany, sprawdź konfigurację Keepalived.

## Kontakt
W przypadku pytań lub problemów, prosimy o kontakt z administratorem systemu.