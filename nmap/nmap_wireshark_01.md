
---

## 🧪 **Практична робота: Аналіз мережевого сканування за допомогою `nmap` та `Wireshark`**

### 🎯 **Мета:**
Навчитися використовувати утиліту `nmap` для сканування хоста та проаналізувати особливості мережевих пакетів різних типів сканування за допомогою `Wireshark`.

---

### ⚙️ **Середовище:**
- **Kali Linux** — як скануючий хост, із запущеним Wireshark (саме тут, щоб не зупускати 2 ВМ з GUI, але при бажанні можна й на цільовій ВМ)
- **Ubuntu server 26.10** — як ціль сканування. 
- Обидва хости знаходяться в **одній NAT-мережі** VirtualBox або VMware (допускаються й інші типи мережевих адаптерів).

---

### ✅ **Крок 1: Визначення IP-адрес**

На обох машинах:

```bash
ip a | grep inet
```

```
IP Kali: `192.168.0.105`
IP Ubuntu Server: `192.168.0.106`
```

---

### ✅ **Крок 2: Запуск Wireshark на Kali**

На Kali Linux:

1. Запусти Wireshark.
2. Вибери інтерфейс, що відповідає NAT (наприклад, `eth0`).
3. Почни перехоплення.
4. (Опціонально) встанови фільтр:  
   ```
   ip.addr == 192.168.0.105 && ip.addr == 192.168.0.106
   ```

---

### ✅ **Крок 3: Проведення сканувань з Kali**

#### 🔹 **1. TCP Connect Scan (повне з'єднання):**

```bash
nmap -sT 192.168.0.106
```

```
Wireshark - ./screenshots/nmap_-st_wireshark.png
terminal - ./screenshots/nmap_-st_terminal.png
```

---

#### 🔹 **2. SYN Scan (половинне сканування):**

```bash
sudo nmap -sS 192.168.0.106
```

```
Wireshark - ./screenshots/nmap_-sS_wireshark.png
terminal - ./screenshots/nmap_-sS_terminal.png
```

---

#### 🔹 **3. UDP Scan:**

```bash
sudo nmap -sU -p 53,67,123 192.168.0.106
```

```
Wireshark - ./screenshots/nmap_-sU_-p_wireshark.png
terminal - ./screenshots/nmap_-sU_-p_terminal.png
```

---

#### 🔹 **4. Ping Scan (без портів):**

```bash
nmap -sn 192.168.0.106
```

```
Wireshark - empty list
terminal - ./screenshots/nmap_-sn_terminal.png
```

---

#### 🔹 **5. OS Detection (змішані пакети):**

```bash
sudo nmap -O 192.168.0.106
```

```
Wireshark - ./screenshots/nmap_-O_wireshark.png
terminal - ./screenshots/nmap_-O_terminal.png
```

---

#### 🔹 **6. Xmas Scan (FIN, PSH, URG):**

```bash
sudo nmap -sX 192.168.0.106
```

```
Wireshark - ./screenshots/nmap_-sX_wireshark.png
terminal - ./screenshots/nmap_-sX_terminal.png
```

---

#### 🔹 **7. FIN Scan (FIN):**

```bash
sudo nmap -sF 192.168.0.106
```

```
Wireshark - ./screenshots/nmap_-sF_wireshark.png
terminal - ./screenshots/nmap_-sF_terminal.png
```

---

### З увімкненим ufw на ubuntu server

```
./screenshots/enable-ufw-ubuntu-server.png \n
./screenshots/enable-ufw-nmap_-sS_wireshark.png
./screenshots/enable-ufw-nmap_-sS_terminal.png
```