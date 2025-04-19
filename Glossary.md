# Glossary: Key Terms and Definitions

In the context of Ashveil and cybersecurity, understanding key terms is crucial for grasping the underlying techniques and methodologies. Below are simple definitions for some of the most important terms used in this tool.

## **DLL Injection**
**Definition**: DLL (Dynamic Link Library) injection is the process of forcing a running process to load and execute a custom, potentially malicious, DLL file. This allows an attacker to run code within the context of the target process without modifying its source code.

**Usage**: Used to install backdoors or perform stealthy code execution without detection by antivirus programs.

## **Memory-Based Execution**
**Definition**: Memory-based execution involves running code directly from the system's memory rather than writing it to the disk. This makes it much harder to detect using traditional antivirus methods that scan files on disk.

**Usage**: Common in advanced malware and persistence techniques to evade detection.

## **C2 (Command and Control) Server**
**Definition**: A Command and Control (C2) server is a remote server that attackers use to communicate with compromised machines. Through the C2 server, attackers can issue commands to infected systems, exfiltrate data, or deploy additional malicious payloads.

**Usage**: Enables remote control of infected machines and acts as the central hub for managing an attack.

## **Rootkit**
**Definition**: A rootkit is a set of software tools designed to hide the existence of certain processes, files, or system data from normal system monitoring tools, often with the intent to maintain privileged access to the victim machine.

**Usage**: Allows attackers to remain undetected on the victim system and maintain long-term control.

## **Shellcode**
**Definition**: Shellcode is a small piece of code used as the payload in an exploit. It often provides an attacker with control over a machine or system. It is typically written in assembly language and injected into memory to execute specific commands.

**Usage**: Common in exploits for vulnerability exploitation, where the shellcode executes a malicious payload.

## **Backdoor**
**Definition**: A backdoor is a hidden method of bypassing regular authentication and obtaining remote access to a system. Backdoors are often installed through exploits, malware, or compromised software.

**Usage**: Enables attackers to maintain access to the victim machine even after the initial compromise.

## **Antivirus Evasion**
**Definition**: Antivirus evasion refers to techniques used by malware to avoid detection by antivirus software. These methods can include modifying the malware code, using memory-based execution, or disguising the malware’s presence on the system.

**Usage**: Essential in advanced malware, especially in cases where the attacker seeks to avoid being detected and removed by security software.

## **Payload**
**Definition**: A payload is the part of the malware that performs the malicious action. In Ashveil, the payload could be a rootkit, backdoor, or other types of malicious code that are injected or executed on the victim machine.

**Usage**: Carries out the attacker's desired action once the victim machine is compromised.

## **Privilege Escalation**
**Definition**: Privilege escalation is the process by which an attacker gains higher-level privileges (such as administrator or system-level access) on a victim machine.

**Usage**: Often used after initial compromise to gain full control over the system and perform actions that require administrative rights.

## **Persistence**
**Definition**: Persistence is the ability of an attacker to maintain access to a system even after the system reboots or security measures are applied.

**Usage**: Achieved by installing backdoors, modifying system configurations, or using rootkits to stay hidden.

## **Exploit**
**Definition**: An exploit is a piece of code or technique that takes advantage of a vulnerability in a system or application to execute arbitrary code. Exploits can be used to gain unauthorized access, execute payloads, or perform other malicious actions.

**Usage**: The primary method by which an attacker gains initial access to a target system.

## **Zero-Day Exploit**
**Definition**: A zero-day exploit refers to a vulnerability that is unknown to the software vendor and does not have a fix. Attackers exploit these vulnerabilities before they are patched.

**Usage**: Highly valuable for attackers as it gives them a window of opportunity before the vulnerability is discovered and patched.


