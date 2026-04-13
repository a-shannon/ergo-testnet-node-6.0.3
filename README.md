# Ergo Testnet Node 6.0.3

Ergo testnet node JAR with **EIP-0050** soft-fork support (treeVersion 3, UnsignedBigInt opcodes).

## Details

| Property | Value |
|----------|-------|
| **File** | `ergo-6.0.3.jar` |
| **Size** | 74.7 MB |
| **Built** | March 5, 2026 |
| **SHA-256** | `2ECCF5106693BCA22FBC12E6E873BF47A82B007F189ABEE503E83CEFFE78E68C` |
| **Network** | Testnet |
| **Node name** | `ergo-testnet-6.0.3` |
| **App version** | `6.0.2-17-SNAPSHOT` |

## Features

- ✅ EIP-0050 soft-fork activated
- ✅ `treeVersion: 3` ErgoTree compilation
- ✅ `UnsignedBigInt` opcodes
- ✅ ErgoTree header byte `0x1b` (version 4 + constant segregation + size flag)

## Quick Start

1. Download `ergo-6.0.3.jar` from the [Releases](https://github.com/a-shannon/ergo-testnet-node-6.0.3/releases) page

2. Create a `testnet.conf`:
```hocon
ergo {
  node {
    mining = false
  }
}

scorex {
  network {
    nodeName = "my-testnet-node"
  }
  restApi {
    apiKeyHash = ""
  }
}
```

3. Run:
```bash
java -Xmx4G -jar ergo-6.0.3.jar --testnet -c testnet.conf
```

The node API will be available at `http://localhost:9052`.

## Verify Integrity

```bash
# Linux/macOS
sha256sum ergo-6.0.3.jar

# Windows PowerShell
Get-FileHash ergo-6.0.3.jar -Algorithm SHA256
```

Expected: `2ECCF5106693BCA22FBC12E6E873BF47A82B007F189ABEE503E83CEFFE78E68C`
