# A3 AMALIY MASHG‘ULOT: AMALLARNI BAJARISH VA RASMLARNI YIG‘ISH TALABLARI (TALAB.MD)

> **Mavzu:** A3. VLAN va DMZ asosida tarmoq segmentatsiyasini loyihalash  
> **Variant:** 1-variant — Router-on-a-stick yordamida USER, ADMIN va DMZ xavfsizlik zonalarini ajratish  
> **Asosiy mezon hujjati:** `TX_A3_1_variant_batafsil.pdf` (100% to'liq qoniqtiriladi)  
> **Yakuniy natija:** Talaba amallarni bajarib, skrinshotlarni `images/` papkasiga saqlaydi; biz esa ushbu dalillar asosida to'liq professional `hisobot.docx` faylini tayyorlab beramiz.

---

## 📌 1. UMUMIY ISH REJASI VA RASMLARNI SAQLASH QOIDASI

Barcha skrinshotlarni loyiha ichidagi **`images/`** papkasiga joylaysiz:
```bash
mkdir -p images
```

Har bir skrinshotni quyidagi jadvalda ko'rsatilganidek **oddiy raqam** (masalan `1.png`, `2.png` ...) yoki **aniq nom** bilan saqlashingiz mumkin.

### 📸 Majburiy Dalil Rasmlari Ro‘yxati (Jami 14 ta asosiy rasm):

| Rasm № | Fayl nomi (qisqa / to'liq) | Qaysi VM / Oyna | Rasmda aynan nimalar ko'rinishi shart? | PDF dagi Dalil ID |
| :---: | :--- | :--- | :--- | :---: |
| **1** | `1.png` yoki `01_hypervisor_topology.png` | **VMware Workstation** oynasi | 4 ta VM (`RTR-1`, `USER-1`, `ADMIN-1`, `WEB-DMZ`) ro'yxati va `A3-TRUNK` LAN Segment sozlamasi | 4-bo'lim (1-dalil) |
| **2** | `2.png` yoki `02_rtr1_subinterfaces.png` | **RTR-1** terminali | `ip -br addr`, `ip -d link show` (vlan 10, 20, 30 subinterfeyslari) va `sysctl net.ipv4.ip_forward` (= 1) | **E1, E6** |
| **3** | `3.png` yoki `03_user1_endpoint.png` | **USER-1** terminali | `hostname`, `ip -br addr`, `ip -d link show` (vlan id 10), `ip route` va gatewayga ping (`ping -c 2 10.10.10.1`) | **E2** |
| **4** | `4.png` yoki `04_admin1_endpoint.png` | **ADMIN-1** terminali | `hostname`, `ip -br addr`, `ip -d link show` (vlan id 20), `ip route` va gatewayga ping (`ping -c 2 10.10.20.1`) | **E3** |
| **5** | `5.png` yoki `05_webdmz_endpoint.png` | **WEB-DMZ** terminali | `hostname`, `ip -br addr`, `ip -d link` (vlan id 30), `ss -lntp` (22 va 80 portlar), `curl http://127.0.0.1/` | **E4** |
| **6** | `6.png` yoki `06_tcpdump_vlan_tags.png` | **RTR-1** terminali | `tcpdump -eni enp0s8 'vlan and (arp or icmp)'` buyrug'ida `vlan 10`, `vlan 20` va `vlan 30` teglari aks etgan qatorlar | **E5** |
| **7** | `7.png` yoki `07_rtr1_nftables_rules.png` | **RTR-1** terminali | `sudo nft -a list table inet a3_filter` natijasi (forward zanjiridagi 5 ta qoida va handle raqamlari) | 1.7-band |
| **8** | `8.png` yoki `08_test_user1.png` | **USER-1** terminali | **T1, T2, T3 sinovlari:** `curl 10.10.30.20` (Ruxsat), `nc -vz -w 3 10.10.30.20 80` (Ruxsat), `nc 22` (Rad/Timeout), `ping` (Rad/100% loss) | **T1, T2, T3** |
| **9** | `9.png` yoki `09_test_admin1.png` | **ADMIN-1** terminali | **T4, T5, T6 sinovlari:** `curl 10.10.30.20` (Ruxsat), `nc 80` (Ruxsat), `nc -vz -w 3 10.10.30.20 22` (Ruxsat), `ping` (Ruxsat/0% loss) | **T4, T5, T6** |
| **10** | `10.png` yoki `10_test_webdmz.png` | **WEB-DMZ** terminali | **T7, T8 sinovlari:** `ping -c 2 -W 2 10.10.10.10` (Rad/100% loss) va `ping -c 2 -W 2 10.10.20.10` (Rad/100% loss) | **T7, T8** |
| **11** | `11.png` yoki `11_rtr1_nftables_counter_logs.png` | **RTR-1** terminali | `sudo nft -a list chain inet a3_filter forward` (counter oshganligi) va `sudo journalctl -k -n 30 --no-pager \| grep 'A3-DROP'` yozuvlari | 1.8-band / 3.3-jadval |
| **12** | `12.png` yoki `12_vlan99_error.png` | **USER-1** terminali | **Nazoratli xatolik:** `ip -d link show enp0s8.99`, `ping 10.10.10.1` (100% loss) va `ip neigh` (INCOMPLETE yoki FAILED holati) | 3.4-jadval (Xatolik) |
| **13** | `13.png` yoki `13_vlan10_restored.png` | **USER-1** terminali | **Aloqani tiklash:** `ping -c 2 10.10.10.1` (0% loss) va `curl --max-time 5 http://10.10.30.20/` (Muvaffaqiyatli HTML chiqishi) | 3.4-jadval (Tiklandi) |
| **14** | `14.png` yoki `14_rtr1_pcap_ruleset_files.png` | **RTR-1** terminali | `ls -lh ~/A3_vlan.pcap ~/A3_ruleset.txt` buyrug'i natijasi (fayllar hajmi bilan) | 1.10-band |
| *(15)* | `15.png` yoki `15_wireshark_pcap.png` *(Ixtiyoriy)* | **Wireshark / Windows 11** | `A3_vlan.pcap` ochilib, `802.1Q Virtual LAN, ID: 10/20/30` sarlavhasi ochilgan holat | 1.6-band |

> **Skrinshotga qo‘yiladigan qat’iy talablar (Baholash mezoniga ko‘ra):**
> 1. Har bir rasmda terminal sarlavhasi yoki buyruq qatoridagi **tugun nomi (`hostname`)** ko'rinishi shart (`rtr-1`, `user-1`, `admin-1`, `web-dmz`).
> 2. Kiritilgan **buyruq** va tizim bergan **natija** bitta kadrda to'liq, kesilmasdan o'qilishi kerak.
> 3. Hech qanday uchinchi tomon tarmoq parollari yoki shaxsiy ma'lumotlar ko'rinmasin.

---

## 🛠 2. BOSQICHMA-BOSQICH AMALIY BUYRUQLAR VA KO‘RSATMA

*(Har bir bosqichni ketma-ket bajaring va ko'rsatilgan joyda rasmga oling)*

### 🔹 0-BOSQICH: VMware Workstation da Muhitni Sozlash

1. VMware Workstation dasturida barcha 4 ta virtual mashina (`RTR-1`, `USER-1`, `ADMIN-1`, `WEB-DMZ`) sozlamasiga kiring (`VM Settings -> Network Adapter`).
2. Yangi **LAN Segment** yarating va unga **`A3-TRUNK`** deb nom bering.
3. Barcha 4 ta VM ning laboratoriya tarmog'i adapterini (masalan `Network Adapter 2`) ushbu **`A3-TRUNK`** ga ulang.
4. *(NAT adapter faqat 1-bosqichdagi paketlarni o'rnatishgacha "Connected" bo'ladi, paketlar o'rnatilgach "Connected" belgisi olib tashlanadi).*
5. 📷 **1-RASMNI OLING (`1.png`):** VMware Workstation oynasida 4 ta VM va Network Adapter `A3-TRUNK` segmentiga ulanganligi aks etsin.

---

### 🔹 1-BOSQICH: Paketlarni O‘rnatish (NAT yordamida)

Har bir VM terminalida paketlarni o'rnating:

* **RTR-1 da:**
  ```bash
  sudo apt update && sudo apt install -y iproute2 nftables tcpdump iputils-ping
  sudo modprobe 8021q
  lsmod | grep 8021q
  ```
* **USER-1 va ADMIN-1 da:**
  ```bash
  sudo apt update && sudo apt install -y iproute2 iputils-ping curl netcat-openbsd tcpdump
  sudo modprobe 8021q
  ```
* **WEB-DMZ da:**
  ```bash
  sudo apt update && sudo apt install -y iproute2 iputils-ping nginx openssh-server tcpdump
  sudo modprobe 8021q
  sudo systemctl enable --now nginx ssh
  ```

> ⚠️ **DIQQAT:** Paketlar o'rnatilgach, VMware sozlamalaridan barcha VMlarning **NAT adapterini o'chirib (Disconnect qilib)** qo'ying! Endi barcha aloqa faqat `A3-TRUNK` orqali bo'ladi.

---

### 🔹 2-BOSQICH: RTR-1 da Router-on-a-stick va Subinterfeyslarni Sozlash

> *Eslatma: Agar sizdagi A3-TRUNK interfeysi `ens38` yoki `enp0s8` bo'lsa, mos ravishda kiriting. Quyida standart `enp0s8` keltirilgan.*

RTR-1 terminalida quyidagi buyruqlarni bajaring:

```bash
TRUNK_IF=enp0s8

sudo modprobe 8021q
sudo ip addr flush dev "$TRUNK_IF"
sudo ip link set "$TRUNK_IF" up

for VID in 10 20 30; do
    sudo ip link delete "$TRUNK_IF.$VID" 2>/dev/null || true
    sudo ip link add link "$TRUNK_IF" name "$TRUNK_IF.$VID" type vlan id "$VID"
    sudo ip link set "$TRUNK_IF.$VID" up
done

sudo ip addr add 10.10.10.1/24 dev "$TRUNK_IF.10"
sudo ip addr add 10.10.20.1/24 dev "$TRUNK_IF.20"
sudo ip addr add 10.10.30.1/24 dev "$TRUNK_IF.30"
sudo sysctl -w net.ipv4.ip_forward=1
```

**Tekshirish va rasm olish:**
```bash
ip -br addr
ip -d link show "$TRUNK_IF.10"
ip -d link show "$TRUNK_IF.20"
ip -d link show "$TRUNK_IF.30"
sysctl net.ipv4.ip_forward
```
📷 **2-RASMNI OLING (`2.png`):** Natijada `enp0s8` da IP yo'qligi, `enp0s8.10`, `enp0s8.20`, `enp0s8.30` subinterfeyslarida gateway IP lari va `net.ipv4.ip_forward = 1` ko'rinsin.

---

### 🔹 3-BOSQICH: USER-1 (VLAN 10) Tugunini Sozlash

USER-1 terminalida:

```bash
LAB_IF=enp0s8

sudo ip addr flush dev "$LAB_IF"
sudo ip link set "$LAB_IF" up
sudo ip link delete "$LAB_IF.10" 2>/dev/null || true
sudo ip link add link "$LAB_IF" name "$LAB_IF.10" type vlan id 10
sudo ip link set "$LAB_IF.10" up
sudo ip addr add 10.10.10.10/24 dev "$LAB_IF.10"
sudo ip route replace default via 10.10.10.1 dev "$LAB_IF.10"
```

**Tekshirish va rasm olish:**
```bash
hostname
ip -br addr
ip -d link show "$LAB_IF.10"
ip route
ping -c 2 10.10.10.1
```
📷 **3-RASMNI OLING (`3.png`):** `hostname user-1`, IP `10.10.10.10/24`, `vlan id 10`, default route va ping 10.10.10.1 ga javob kelgani (0% loss) ko'rinsin.

---

### 🔹 4-BOSQICH: ADMIN-1 (VLAN 20) Tugunini Sozlash

ADMIN-1 terminalida:

```bash
LAB_IF=enp0s8

sudo ip addr flush dev "$LAB_IF"
sudo ip link set "$LAB_IF" up
sudo ip link delete "$LAB_IF.20" 2>/dev/null || true
sudo ip link add link "$LAB_IF" name "$LAB_IF.20" type vlan id 20
sudo ip link set "$LAB_IF.20" up
sudo ip addr add 10.10.20.10/24 dev "$LAB_IF.20"
sudo ip route replace default via 10.10.20.1 dev "$LAB_IF.20"
```

**Tekshirish va rasm olish:**
```bash
hostname
ip -br addr
ip -d link show "$LAB_IF.20"
ip route
ping -c 2 10.10.20.1
```
📷 **4-RASMNI OLING (`4.png`):** `hostname admin-1`, IP `10.10.20.10/24`, `vlan id 20`, default route va ping 10.10.20.1 ga javob (0% loss) ko'rinsin.

---

### 🔹 5-BOSQICH: WEB-DMZ (VLAN 30) Serverini Sozlash

WEB-DMZ terminalida:

```bash
LAB_IF=enp0s8

sudo ip addr flush dev "$LAB_IF"
sudo ip link set "$LAB_IF" up
sudo ip link delete "$LAB_IF.30" 2>/dev/null || true
sudo ip link add link "$LAB_IF" name "$LAB_IF.30" type vlan id 30
sudo ip link set "$LAB_IF.30" up
sudo ip addr add 10.10.30.20/24 dev "$LAB_IF.30"
sudo ip route replace default via 10.10.30.1 dev "$LAB_IF.30"

# Sinov veb-sahifasini joylaymiz
echo '<h1>A3 DMZ web service</h1><p>VLAN 30: 10.10.30.20</p>' | sudo tee /var/www/html/index.html
sudo nginx -t
sudo systemctl reload nginx
```

**Tekshirish va rasm olish:**
```bash
hostname
ip -br addr
ip -d link show "$LAB_IF.30"
ip route
ping -c 2 10.10.30.1
sudo systemctl is-active nginx ssh
sudo ss -lntp | grep -E ':(22|80)\b'
curl http://127.0.0.1/
```
📷 **5-RASMNI OLING (`5.png`):** `hostname web-dmz`, IP `10.10.30.20/24`, `vlan id 30`, 22 va 80 portlar tinglayotgani (`LISTEN`) va `curl` da HTML sahifa chiqqani ko'rinsin.

---

### 🔹 6-BOSQICH: IEEE 802.1Q Teglarini tcpdump Bilan Dalillash va PCAP Saqlash

1. **RTR-1 terminalida jonli kuzatish buyrug'ini ishga tushiring:**
   ```bash
   TRUNK_IF=enp0s8
   sudo tcpdump -eni "$TRUNK_IF" 'vlan and (arp or icmp)' -c 18
   ```
2. Ushbu buyruq ishlab turganda boshqa oynalardan:
   * USER-1 da: `ping -c 2 10.10.10.1`
   * ADMIN-1 da: `ping -c 2 10.10.20.1`
   * WEB-DMZ da: `ping -c 2 10.10.30.1`
3. 📷 **6-RASMNI OLING (`6.png`):** RTR-1 dagi `tcpdump` chiqishida **`vlan 10`**, **`vlan 20`** va **`vlan 30`** yozuvlari bilan ARP/ICMP paketlari ko'rinsin.
4. **PCAP faylini yozib oling:**
   ```bash
   sudo timeout 20 tcpdump -eni "$TRUNK_IF" vlan -w ~/A3_vlan.pcap
   ```
   *(Bu 20 soniya ichida endpointlardan ping yoki curl qilib turing, keyin fayl saqlanadi).*

---

### 🔹 7-BOSQICH: RTR-1 da Minimal DMZ nftables Ruxsat Siyosatini O‘rnatish

RTR-1 terminalida:

```bash
sudo nft delete table inet a3_filter 2>/dev/null || true
sudo nft add table inet a3_filter
sudo nft 'add chain inet a3_filter forward { type filter hook forward priority 0; policy drop; }'
sudo nft add rule inet a3_filter forward ct state established,related accept
sudo nft add rule inet a3_filter forward iifname "enp0s8.10" oifname "enp0s8.30" ip daddr 10.10.30.20 tcp dport 80 accept
sudo nft add rule inet a3_filter forward iifname "enp0s8.20" oifname "enp0s8.30" ip daddr 10.10.30.20 tcp dport '{ 22, 80 }' accept
sudo nft add rule inet a3_filter forward iifname "enp0s8.20" oifname "enp0s8.30" ip daddr 10.10.30.20 icmp type echo-request accept
sudo nft add rule inet a3_filter forward limit rate 5/minute log prefix \'A3-DROP \' counter drop
```

**Qoidalarni tekshirish va saqlash:**
```bash
sudo nft -a list table inet a3_filter | tee ~/A3_ruleset.txt
```
📷 **7-RASMNI OLING (`7.png`):** `nft -a list table inet a3_filter` natijasi (policy drop, established,related, 80/tcp, {22, 80}, icmp, va drop log qoidalari handle lari bilan) ko'rinsin.

---

### 🔹 8-BOSQICH: Ruxsat va Rad Etish Sinovlari (8 ta test: T1 - T8)

#### 8.1. USER-1 terminalidan (T1, T2, T3):
```bash
# T1: HTTP 80 (Ruxsat)
curl --max-time 5 http://10.10.30.20/
nc -vz -w 3 10.10.30.20 80

# T2: SSH 22 (Rad / Timeout)
nc -vz -w 3 10.10.30.20 22

# T3: ICMP (Rad / 100% loss)
ping -c 2 -W 2 10.10.30.20
```
📷 **8-RASMNI OLING (`8.png`):** USER-1 da HTTP ochilgani, 22-port timeout bo'lgani va Ping 100% loss bo'lgani aniq ko'rinsin.

#### 8.2. ADMIN-1 terminalidan (T4, T5, T6):
```bash
# T4: HTTP 80 (Ruxsat)
curl --max-time 5 http://10.10.30.20/
nc -vz -w 3 10.10.30.20 80

# T5: SSH 22 (Ruxsat)
nc -vz -w 3 10.10.30.20 22

# T6: ICMP Ping (Ruxsat / 0% loss)
ping -c 2 -W 2 10.10.30.20
```
📷 **9-RASMNI OLING (`9.png`):** ADMIN-1 da barcha 4 ta so'rov (curl, nc 80, nc 22, ping) muvaffaqiyatli (`succeeded`, `0% loss`) o'tgani ko'rinsin.

#### 8.3. WEB-DMZ terminalidan (T7, T8):
```bash
# T7: DMZ -> USER (Rad / 100% loss)
ping -c 2 -W 2 10.10.10.10

# T8: DMZ -> ADMIN (Rad / 100% loss)
ping -c 2 -W 2 10.10.20.10
```
📷 **10-RASMNI OLING (`10.png`):** WEB-DMZ dan ichki zonalarga yuborilgan pinglar 100% packet loss bilan rad etilgani ko'rinsin.

#### 8.4. RTR-1 da hisoblagich va xavfsizlik jurnalini tekshirish:
```bash
sudo nft -a list chain inet a3_filter forward
sudo journalctl -k -n 30 --no-pager | grep 'A3-DROP'
```
📷 **11-RASMNI OLING (`11.png`):** `counter packets ... bytes ...` soni oshgani hamda kernel jurnalidagi `A3-DROP: ... SRC=10.10.10.10 ... DPT=22` va `SRC=10.10.30.20` qatorlari ko'rinsin.

---

### 🔹 9-BOSQICH: Nazoratli Xatolik — USER-1 ni VLAN 99 ga Ulash va Tahlil

USER-1 terminalida:

```bash
LAB_IF=enp0s8

sudo ip link delete "$LAB_IF.10"
sudo ip link add link "$LAB_IF" name "$LAB_IF.99" type vlan id 99
sudo ip link set "$LAB_IF.99" up
sudo ip addr add 10.10.10.10/24 dev "$LAB_IF.99"
sudo ip route replace default via 10.10.10.1 dev "$LAB_IF.99"

# Tekshiramiz:
ip -d link show "$LAB_IF.99"
ping -c 2 -W 2 10.10.10.1
ip neigh show dev "$LAB_IF.99"
```
📷 **12-RASMNI OLING (`12.png`):** `vlan id 99` ko'rinishi, ping 100% loss bo'lgani va `ip neigh` natijasida `10.10.10.1 ... FAILED` yoki `INCOMPLETE` yozuvi ko'rinsin.

---

### 🔹 10-BOSQICH: VLAN 10 Konfiguratsiyasini Tiklash

USER-1 terminalida:

```bash
LAB_IF=enp0s8

sudo ip link delete "$LAB_IF.99"
sudo ip link add link "$LAB_IF" name "$LAB_IF.10" type vlan id 10
sudo ip link set "$LAB_IF.10" up
sudo ip addr add 10.10.10.10/24 dev "$LAB_IF.10"
sudo ip route replace default via 10.10.10.1 dev "$LAB_IF.10"

# Tiklanganini tekshiramiz:
ping -c 2 10.10.10.1
curl --max-time 5 http://10.10.30.20/
```
📷 **13-RASMNI OLING (`13.png`):** Gatewayga ping 0% loss bo'lib ishlagani va DMZ dagi veb-sahifa yana ochilgani (`A3 DMZ web service`) ko'rinsin.

---

### 🔹 11-BOSQICH: RTR-1 da Yakuniy Fayllarni Tekshirish

RTR-1 terminalida:
```bash
ls -lh ~/A3_vlan.pcap ~/A3_ruleset.txt
```
📷 **14-RASMNI OLING (`14.png`):** Har ikkala dalil fayli yaratilgani va ularning hajmi ko'rinsin.

*(Ixtiyoriy: Agar Windows 11 yoki xostingizda `A3_vlan.pcap` ni Wireshark da ochsangiz, `vlan` filtrini berib, 802.1Q tegi ochilgan holatda `15.png` qilib saqlang).*

---

## 📋 3. PDF TALABIDAGI TO‘LDIRILADIGAN NATIJA JADVALLARI (SIZGA TAYYOR ASOS)

Biz tayyorlaydigan `hisobot.docx` da quyidagi jadvallar to'liq, professional tarzda aks ettiriladi:

### 3.1. VLAN va Adreslash Rejasi
| VLAN ID | Zona | Subnet | Gateway | VM / Tugun | IP Manzil | Subinterfeys | Dalil ID |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **10** | USER | 10.10.10.0/24 | 10.10.10.1 | USER-1 | 10.10.10.10 | `enp0s8.10` | E2, 3.png |
| **20** | ADMIN | 10.10.20.0/24 | 10.10.20.1 | ADMIN-1 | 10.10.20.10 | `enp0s8.20` | E3, 4.png |
| **30** | DMZ | 10.10.30.0/24 | 10.10.30.1 | WEB-DMZ | 10.10.30.20 | `enp0s8.30` | E4, 5.png |

### 3.2. 802.1Q Teg va Interfeys Dalillari
| Dalil ID | VM | Buyruq / Manba | Kutiladigan Natija | Haqiqiy Kuzatuv | Holati |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **E1** | RTR-1 | `ip -d link` | `vlan id 10/20/30` | 3 ta subinterfeysda mos ID lar tasdiqlandi | Muvaffaqiyatli |
| **E2** | USER-1 | `ip -d link` | `vlan id 10` | `enp0s8.10` da vlan 10 tasdiqlandi | Muvaffaqiyatli |
| **E3** | ADMIN-1 | `ip -d link` | `vlan id 20` | `enp0s8.20` da vlan 20 tasdiqlandi | Muvaffaqiyatli |
| **E4** | WEB-DMZ | `ip -d link` | `vlan id 30` | `enp0s8.30` da vlan 30 tasdiqlandi | Muvaffaqiyatli |
| **E5** | RTR-1 | `tcpdump -eni ...` | `vlan 10/20/30` tegli kadrlar | L2 Ethernet freymida 802.1Q teglanishi qayd etildi | Muvaffaqiyatli |
| **E6** | RTR-1 | `sysctl net.ipv4.ip_forward` | `net.ipv4.ip_forward = 1` | Yadro darajasida marshrutlash yoqilgan | Muvaffaqiyatli |

### 3.3. Ruxsat Matritsasi va Test Natijalari
| Test ID | Manba $\rightarrow$ Maqsad | Xizmat / Port | Kutilgan | Haqiqiy Natija | Counter / Jurnal Dalili | Holat |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **T1** | USER $\rightarrow$ DMZ | HTTP 80/tcp | **Ruxsat** | HTML chiqdi (HTTP 200) | `enp0s8.10 -> enp0s8.30 dport 80 accept` | Muvaffaqiyatli |
| **T2** | USER $\rightarrow$ DMZ | SSH 22/tcp | **Rad** | Timeout (Ulanmadi) | `A3-DROP: ... DPT=22 counter oshdi` | Muvaffaqiyatli |
| **T3** | USER $\rightarrow$ DMZ | ICMP (Ping) | **Rad** | 100% packet loss | `A3-DROP: ... PROTO=ICMP counter oshdi` | Muvaffaqiyatli |
| **T4** | ADMIN $\rightarrow$ DMZ | HTTP 80/tcp | **Ruxsat** | HTML chiqdi (HTTP 200) | `enp0s8.20 -> enp0s8.30 dport 80 accept` | Muvaffaqiyatli |
| **T5** | ADMIN $\rightarrow$ DMZ | SSH 22/tcp | **Ruxsat** | Port ochiq (Succeeded) | `enp0s8.20 -> enp0s8.30 dport 22 accept` | Muvaffaqiyatli |
| **T6** | ADMIN $\rightarrow$ DMZ | ICMP (Ping) | **Ruxsat** | 0% packet loss | `icmp type echo-request accept` | Muvaffaqiyatli |
| **T7** | DMZ $\rightarrow$ USER | ICMP / Yangi oqim | **Rad** | 100% packet loss | `A3-DROP: ... SRC=10.10.30.20 counter oshdi` | Muvaffaqiyatli |
| **T8** | DMZ $\rightarrow$ ADMIN | ICMP / Yangi oqim | **Rad** | 100% packet loss | `A3-DROP: ... SRC=10.10.30.20 counter oshdi` | Muvaffaqiyatli |

### 3.4. Nazoratli Xatolik va Tiklash Jurnali
| Bosqich | Kuzatilgan Alomat | Tekshiruv | Aniqlangan Sabab | Tiklash Qadami | Yakuniy Natija |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **VLAN 99** | Gateway ping yo'q, web ochilmaydi | `ip -d link`, `ping`, `ip neigh` | RTR-1 da VLAN 99 subinterfeysi yo'q, L2 broadcast mos kelmay ARP `INCOMPLETE` bo'ldi | `ip link delete enp0s8.99` va VLAN 10 qayta yaratildi | Xatolik sababi to'liq isbotlandi |
| **VLAN 10** | Ping va HTTP yana ishlay boshladi | `ping 10.10.10.1`, `curl` | VLAN ID routerdagi subinterfeys bilan yana mos keldi | Sozlamalar tekshirildi | Aloqa 100% tiklandi |

### 3.5. Segmentatsiya Loyihasi Bo‘yicha Xulosa Matritsasi
1. **VLAN broadcast domenini qanday ajratdi?**  
   *Javob:* IEEE 802.1Q sarlavhasidagi 12-bitli VID (10, 20, 30) yordamida yagona umumiy virtual kabel ustida 3 ta mustaqil L2 broadcast domeni hosil qilindi.
2. **DMZ ichki zonadan qanday ajratildi?**  
   *Javob:* WEB-DMZ alohida VLAN 30 va 10.10.30.0/24 tarmog'iga joylashtirilib, nftables forward zanjirida `policy drop` hamda faqat `established,related` o'tishi orqali DMZ dan ichkariga yangi sessiya ochish taqiqlandi.
3. **Qaysi ruxsat eng kam vakolat (Least Privilege) tamoyiliga mos?**  
   *Javob:* USER-1 mijoziga faqat veb-xizmatdan foydalanish uchun 80/tcp ga ruxsat berilib, boshqaruv (22/tcp) va tarmoq razvedkasi (ICMP) qat'iy taqiqlanganligi.
4. **Virtual modelning real managed switchdan farqi nima?**  
   *Javob:* Real tarmoqda oxirgi qurilma oddiy (untagged) kadr yuboradi va switch porti unga teg qo'yadi. Ushbu virtual muhitda esa har bir VM o'zining teglangan freymini Linux yadrosidagi `8021q` drayveri orqali o'zi generatsiya qiladi.
5. **Sozlamani doimiylashtirish (Persistence) uchun nima kerak?**  
   *Javob:* Interfeys sozlamalarini `/etc/netplan/*.yaml` faylida `vlans:` bo'limi ostida tavsiflash hamda nftables qoidalarini `/etc/nftables.conf` ga saqlab `systemctl enable nftables` qilish kerak.

---

## 🎯 4. BAHOLASH MEZONI — 10/10 BALL OLISH TALABLARI

| Mezon | Ball | Talab qilinadigan narsa | Qanday qoniqtiriladi? |
| :--- | :---: | :--- | :--- |
| **Topologiya va VLAN reja** | **1.0** | A3-TRUNK, 3 ta zona, subnet/gateway va matritsa | `1.png` skrinshoti va 3.1-jadval orqali |
| **RTR-1 router-on-a-stick** | **1.5** | 10/20/30 subinterfeys, gatewaylar va ip_forward | `2.png` skrinshoti va E1, E6 dalillari orqali |
| **Endpoint va DMZ sozlamasi** | **1.0** | Har endpointda 1 ta VLAN; WEB-DMZ da 22/80 | `3.png`, `4.png`, `5.png` skrinshotlari orqali |
| **802.1Q dalili** | **1.5** | tcpdump/PCAP da 3 ta teg va mos trafik | `6.png`, `14.png` va `A3_vlan.pcap` orqali |
| **Minimal zonalararo siyosat** | **2.0** | default deny, established/related va aniq qoidalar | `7.png` skrinshoti va `A3_ruleset.txt` orqali |
| **Ijobiy va salbiy testlar** | **1.5** | 8 ta test natijasi counter/jurnal bilan asoslangan | `8.png`, `9.png`, `10.png`, `11.png` orqali |
| **Nazoratli xato va tiklash** | **0.5** | VLAN 99 sababi tahlil qilinib, VLAN 10 tiklangan | `12.png`, `13.png` skrinshotlari orqali |
| **Hisobot va himoya** | **1.0** | Fayllar/jadvallar to'liq, professional xulosa | Biz tayyorlab beradigan `hisobot.docx` orqali |
| **JAMI** | **10.0** | **Maksimal natija** | **100% to'liq qoplanadi** |

---

## 📚 5. FOYDALANILGAN RASMIY MANBALAR

1. **Linux ip-link Documentation:** https://man7.org/linux/man-pages/man8/ip-link.8.html  
2. **Ubuntu Server Firewalls and nftables:** https://documentation.ubuntu.com/server/how-to/security/firewalls/  
3. **Netfilter Project nftables Wiki:** https://wiki.nftables.org/wiki-nftables/  
4. **IEEE 802.1Q Bridges and Bridged Networks:** https://standards.ieee.org/ieee/802.1Q/  
5. **Tcpdump / Libpcap Manual:** https://www.tcpdump.org/manpages/tcpdump.1.html  
6. **RFC 1918 — Address Allocation for Private Internets:** https://datatracker.ietf.org/doc/html/rfc1918  

---

## 🚀 6. SIZNING KEYINGI QADAMINGIZ:

1. Ushbu qo'llanmaga qarab amallarni VM larda bajaring;
2. Skrinshotlarni `images/` papkasiga `1.png`, `2.png` ... `14.png` tartibida tashlang;
3. Tayyor bo'lgach, menga **"Rasmlarni tashladim, hisobot.docx ni tayyorla"** deb yozing;
4. Men darhol barcha jadvallar, dalil rasmlari va ilmiy izohlari bilan to'liq **`hisobot.docx`** faylini yaratib beraman!
