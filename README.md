# devasc_
ifconfig
import os
import time
import re

def get_interfaces():
    """Ambil informasi interface dari ifconfig"""
    result = os.popen("ifconfig").read()
    interfaces = re.split(r'\n(?=\S)', result.strip())
    data = []

    for interface in interfaces:
        name_match = re.match(r'^(\S+)', interface)
        if not name_match:
            continue
        name = name_match.group(1)

        # Ambil IP
        ip_match = re.search(r'inet (\d+\.\d+\.\d+\.\d+)', interface)
        ip = ip_match.group(1) if ip_match else "Tidak ada IP"

        # Ambil MAC
        mac_match = re.search(r'ether ([\da-fA-F:]+)', interface)
        mac = mac_match.group(1) if mac_match else "Tidak ada MAC"

        # Status up/down
        status = "UP" if "UP" in interface else "DOWN"

        data.append({
            "name": name,
            "ip": ip,
            "mac": mac,
            "status": status
        })
    return data

def display_interfaces():
    """Tampilkan info jaringan di terminal"""
    os.system("clear")
    print("🌐 Real-Time Network Interface Monitor - by Rio")
    print("=" * 65)
    interfaces = get_interfaces()

    for i in interfaces:
        color = "\033[92m" if i['status'] == "UP" else "\033[91m"
        reset = "\033[0m"
        print(f"{color}{i['name']:<10}{reset} | IP: {i['ip']:<15} | MAC: {i['mac']:<17} | Status: {i['status']}")
    print("=" * 65)
    print("Tekan Ctrl + C untuk keluar")

def main():
    try:
        while True:
            display_interfaces()
            time.sleep(2)
    except KeyboardInterrupt:
        print("\n❌ Dihentikan oleh user.")

if __name__ == "__main__":
    main()
