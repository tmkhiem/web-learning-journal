# Basic Networking

## Introduction

Networking is the foundation of the internet and web technologies. Understanding how computers communicate is essential for anyone working with web development.

## What is a Network?

A **network** is a collection of computers and devices connected together to share resources and information. The internet is the largest network, connecting billions of devices worldwide.

## Key Networking Concepts

### IP Addresses

Every device on a network has a unique identifier called an **IP address** (Internet Protocol address). Think of it like a postal address for your computer.

- **IPv4**: Uses four numbers separated by dots (e.g., `192.168.1.1`)
- **IPv6**: Uses eight groups of hexadecimal numbers (e.g., `2001:0db8:85a3:0000:0000:8a2e:0370:7334`)

### Domain Names

Since IP addresses are hard to remember, we use **domain names** (like `www.example.com`) instead. The **Domain Name System (DNS)** translates domain names into IP addresses.

### Ports

**Ports** are virtual endpoints for communication on a device. They allow multiple services to run on the same IP address. Common ports include:

- Port 80: HTTP (web traffic)
- Port 443: HTTPS (secure web traffic)
- Port 22: SSH (secure shell)

### Client-Server Model

Most web communication follows the **client-server model**:

- **Client**: The device requesting information (like your web browser)
- **Server**: The device providing information (like a web server hosting a website)

### TCP/IP

**TCP/IP** (Transmission Control Protocol/Internet Protocol) is the fundamental protocol suite that makes internet communication possible:

- **IP**: Handles addressing and routing of data packets
- **TCP**: Ensures reliable, ordered delivery of data

## Data Transmission

When you request a web page:

1. Your browser (client) sends a request to the server's IP address
2. The request is broken into small **packets**
3. Packets travel through multiple **routers** across the network
4. The server receives the packets, processes the request
5. The server sends back response packets
6. Your browser reassembles the packets and displays the page

## Network Layers

The internet works through multiple layers, each with specific responsibilities:

1. **Application Layer**: Where user applications operate (HTTP, FTP, etc.)
2. **Transport Layer**: Manages end-to-end communication (TCP, UDP)
3. **Network Layer**: Handles routing and addressing (IP)
4. **Link Layer**: Manages physical network connections

## Key Takeaways

- Networks allow computers to communicate and share resources
- IP addresses uniquely identify devices on a network
- DNS translates human-readable domain names to IP addresses
- Ports allow multiple services to run on the same device
- The client-server model is fundamental to web communication
- TCP/IP ensures reliable data transmission across the internet

## Next Steps

Now that you understand basic networking, learn about [The HTTP Protocol](./02-http-protocol.md), which builds on these networking fundamentals to enable web communication.
