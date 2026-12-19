# SOC Home Lab — Giám sát & Ứng phó sự cố (06 kịch bản thực nghiệm)

Lab thực hành cá nhân mô phỏng 6 kỹ thuật tấn công phổ biến trong môi trường doanh nghiệp, kèm quy trình phát hiện trên SIEM và ứng phó sự cố (Incident Response) cho từng kịch bản.

**Môi trường:** VMware Workstation · Wazuh SIEM (Manager/Indexer/Dashboard) · Sysmon · Kali Linux · Ubuntu Server · Windows Server

## Cấu trúc repository

```
soc-home-lab/
├── README/
│   └── README.md                     ← file này
├── rules/
│   └── all_custom_rules.xml          ← toàn bộ custom rule của 6 bài lab
├── lab1-privilege-escalation.pdf
├── lab2-ransomware-ai-agent.pdf
├── lab3-insider-threat.pdf
├── lab4-bruteforce-ssh-rdp.pdf
├── lab5-reverse-shell.pdf
└── lab6-network-scanning.pdf
```

## Danh sách 6 kịch bản

| # | Kịch bản | Kỹ thuật MITRE ATT&CK | File báo cáo |
|---|---|---|---|
| 1 | Leo thang đặc quyền trên Linux (sudo `find` abuse) | T1548.003 | [lab1-privilege-escalation.pdf](../lab1-privilege-escalation.pdf) |
| 2 | Ransomware qua tệp cấu hình AI Agent giả mạo | T1059.006, T1486 | [lab2-ransomware-ai-agent.pdf](../lab2-ransomware-ai-agent.pdf) |
| 3 | Insider Threat — đánh cắp dữ liệu nội bộ (curl exfiltration) | T1048, T1567 | [lab3-insider-threat.pdf](../lab3-insider-threat.pdf) |
| 4 | Brute Force SSH / RDP | T1110 | [lab4-bruteforce-ssh-rdp.pdf](../lab4-bruteforce-ssh-rdp.pdf) |
| 5 | Reverse Shell trên Windows Server (Metasploit) | T1136, T1098 | [lab5-reverse-shell.pdf](../lab5-reverse-shell.pdf) |
| 6 | Network Scanning & Reconnaissance (Nmap) | T1046 | [lab6-network-scanning.pdf](../lab6-network-scanning.pdf) |

## Quy trình thực hiện mỗi kịch bản

Mỗi file PDF đều theo cùng một cấu trúc:

1. **Mô tả tình huống & mô hình lab** — máy ảo, IP, vai trò từng máy.
2. **Thực hiện tấn công** — mô phỏng kỹ thuật tấn công trong môi trường cô lập.
3. **Phát hiện trên SIEM** — đối chiếu log Sysmon/Wazuh, xác định khoảng trống phát hiện trước khi có rule.
4. **Viết Custom Rule** — bổ sung rule trên Wazuh, ánh xạ MITRE ATT&CK (toàn bộ rule được gộp tại [`rules/all_custom_rules.xml`](../rules/all_custom_rules.xml)).
5. **Xử lý sự cố (Incident Response)** — containment, eradication, recovery theo từng kịch bản.

## Công cụ sử dụng

Wazuh (SIEM), Sysmon, Nmap, Hydra, Metasploit Framework (msfvenom), curl, PowerShell, Bash.

## Lưu ý

Toàn bộ các bài lab được thực hiện trong mạng nội bộ cô lập (NAT/Host-only trên VMware), phục vụ mục đích học tập. Các địa chỉ IP trong tài liệu là IP nội bộ của môi trường lab, không phải hệ thống thật.
