
# Nmap Security Scanning – Practical Lab

## 1. Introduction

Nmap (Network Mapper) is an open-source tool used for network discovery and security auditing. It helps identify active hosts, open ports, and running services.

## 2. Objectives

- Understand Nmap and its purpose.
- Learn basic Nmap commands.
- Identify open ports on authorized systems.
- Understand service detection.
- Document scan results.

## 3. Tool Used

- Nmap
- Terminal
- macOS / Linux

## 4. Basic Nmap Commands

### Exercise 1: Check Nmap Version

```bash
nmap --version
```

### Exercise 2: Scan Localhost

```bash
nmap 127.0.0.1
```

### Exercise 3: Scan Specific Ports

```bash
nmap -p 22,80,443 127.0.0.1
```

### Exercise 4: Detect Running Services

```bash
nmap -sV 127.0.0.1
```

### Exercise 5: Scan a Specific Port Range

```bash
nmap -p 1-100 127.0.0.1
```

### Exercise 6: Save Scan Results

```bash
nmap -oN scan-results.txt 127.0.0.1
```

## 5. Understanding Scan Results

Nmap generally reports the following port states:

| State | Meaning |
|---|---|
| Open | A service is listening on the port |
| Closed | Port is reachable but no service is listening |
| Filtered | Firewall or network filtering prevents a clear result |

## 6. Practical Lab Procedure

1. Open the terminal.
2. Check whether Nmap is installed.
3. Scan the localhost (127.0.0.1).
4. Observe the port states.
5. Perform service detection.
6. Save the scan results.
7. Document the findings.

## 7. Security Observations

- Open ports may expose network services.
- Unnecessary services should be disabled.
- Network scanning helps identify potential security risks.
- Firewall rules help control network access.

## 8. Safety Guidelines

- Scan only systems you own or have explicit permission to test.
- Use localhost for initial practice.
- Do not scan public networks without authorization.

## 9. Learning Outcomes

- Understood the purpose of Nmap.
- Practiced basic port scanning.
- Learned service detection.
- Understood common port states.
- Learned to save and document scan results.

## 10. Conclusion

This practical exercise introduced Nmap as a network discovery and security auditing tool. It provided hands-on experience with basic scanning commands and interpreting network scan results.
