[README.md](https://github.com/user-attachments/files/30440913/README.md)
# CODSOFT_TASKSNO1# CODSOFT

This repository contains all tasks completed as part of the CodSoft
internship program. Each task lives in its own folder with a
self-contained project, its own README, and setup instructions.

## 📋 Tasks

| # | Task | Tech Stack | Folder |
|---|------|-----------|--------|
| 1 | Network Packet Analyzer | Python, Scapy | [`TASK1_Network_Packet_Analyzer`](./TASK1_Network_Packet_Analyzer) |
| 2 | *Coming soon* | | |
| 3 | *Coming soon* | | |
| 4 | *Coming soon* | | |

*(Add a new row here each time you push a new task.)*

## 🗂️ Repository structure

```
CODSOFT/
├── README.md                              # you are here
├── TASK1_Network_Packet_Analyzer/
│   ├── main.py
│   ├── analyzer/
│   │   ├── __init__.py
│   │   ├── capture.py
│   │   ├── parser.py
│   │   └── display.py
│   ├── requirements.txt
│   └── README.md
├── TASK2_.../
└── TASK3_.../
```

## 📌 Task 1: Network Packet Analyzer

A cross-platform CLI tool built with Python and Scapy that captures live
network traffic, identifies protocols (TCP, UDP, ICMP, ARP, DNS, and
best-effort HTTP), extracts key fields (source/destination IP, ports,
packet size, payload), and presents results in a structured, colorized
CLI table. Captures can also be exported to `.pcap` for inspection in
Wireshark.

➡️ Full details, setup, and usage instructions: see
[`TASK1_Network_Packet_Analyzer/README.md`](./TASK1_Network_Packet_Analyzer/README.md)

**Quick start:**
```bash
cd TASK1_Network_Packet_Analyzer
pip install -r requirements.txt
sudo python3 main.py -c 20      # Linux/macOS
# Windows: run as Administrator, Npcap required
```

## 🛠️ How to run any task

Each task folder is self-contained. Navigate into the folder and follow
its own `README.md` for exact setup/run steps — dependencies and run
commands differ per task.

## 👤 Author

Dheeraj — B.Tech, GBPUAT Pantnagar
CodSoft Internship Submission

## 📄 License

This repository is submitted for educational/internship evaluation
purposes as part of the CodSoft program.
