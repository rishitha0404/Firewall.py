# Firewall.py
firewall_rules = {
    80: "HTTP",
    443: "HTTPS",
    22: "SSH",
    53: "DNS"
}

blocked_ports = [23, 25, 21]

def check_firewall(port):
    if port in blocked_ports:
        print("ACCESS DENIED - Port is blocked!")
    elif port in firewall_rules:
        print("ACCESS ALLOWED -", firewall_rules[port])
    else:
        print("ACCESS DENIED - Unknown port!")

print("===== PYTHON FIREWALL =====")

while True:
    try:
        port = int(input("\nEnter port number (0 to exit): "))

        if port == 0:
            print("Firewall stopped.")
            break

        check_firewall(port)

    except ValueError:
        print("Please enter a valid number.")
