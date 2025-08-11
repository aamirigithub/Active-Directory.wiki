Active Directory Common Replication Errors
> 1. * * 1. RPC Server Unavilable (1722)
> 1. * * 2. DNS Lookup failures
> 1. * * 1. Access denied (5)
> 1. * * 1. Insuffucuent rights (8453)
> 1. * * 1. Toology Issues (1311)
> 1. * * 1. USN Rollback (8456)
> 1. * * 1. Lingering Objects (8606)
> 1. * * 1. Intersight Transport Issues


# Active Directory Replication Errors: Troubleshooting Guide

Active Directory replication errors can cause serious issues in your domain environment. Here's a comprehensive guide to troubleshooting these problems:

## Common Replication Errors

1. **RPC Server Unavailable (1722)**
2. **DNS Lookup Failures**
3. **Access Denied (5)**
4. **Insufficient Rights (8453)**
5. **Topology Issues (1311)**
6. **USN Rollback (8456)**
7. **Lingering Objects (8606)**
8. **Intersite Transport Issues**

## Step-by-Step Troubleshooting

### Step 1: Verify Basic Connectivity
1. **Ping test**: Ensure DCs can ping each other
   ```cmd
   ping <partner_DC_FQDN>
   ```
2. **Check firewall**: Verify ports 389, 445, 464, 3268, 88, 53 are open
3. **Test RPC connectivity**:
   ```cmd
   dcdiag /test:netlogons /s:<partner_DC>
   ```

### Step 2: Check Replication Status
1. Run basic replication check:
   ```cmd
   repadmin /showrepl
   ```
2. Check for specific errors:
   ```cmd
   repadmin /replsummary
   ```

### Step 3: Verify DNS Configuration
1. Ensure all DCs register their records:
   ```cmd
   dcdiag /test:dns /v
   ```
2. Check SRV records:
   ```cmd
   nslookup -type=srv _ldap._tcp.<domain>
   ```

### Step 4: Check Time Synchronization
1. Verify time differences (<5 minutes):
   ```cmd
   w32tm /stripchart /computer:<partner_DC>
   ```
2. Check time source hierarchy:
   ```cmd
   w32tm /query /status
   ```

### Step 5: Examine Event Logs
1. Check Directory Service logs for errors
2. Look for specific Event IDs:
   - 1311, 1925 (Topology issues)
   - 2087, 2088 (DNS issues)
   - 8614, 8615 (Replication latency)

### Step 6: Force Replication
1. Try manual replication:
   ```cmd
   repadmin /syncall /AdeP
   ```
2. For specific partition:
   ```cmd
   repadmin /syncall <source_DC> <destination_DC> <partition_DN>
   ```

### Step 7: Check for USN Rollback
1. Look for Event ID 2042
2. Verify USN consistency:
   ```cmd
   repadmin /showutdvec <DC> <partition_DN>
   ```

### Step 8: Verify SYSVOL Replication
1. Check SYSVOL state:
   ```cmd
   dcdiag /test:frssysvol
   ```
2. Compare SYSVOL contents between DCs

### Step 9: Check for Lingering Objects
1. Identify potential lingering objects:
   ```cmd
   repadmin /removelingeringobjects <DC_GUID> <source_DC> <partition_DN> /advisory_mode
   ```

### Step 10: Advanced Diagnostics
1. Use DCDIAG for comprehensive tests:
   ```cmd
   dcdiag /v /c /e
   ```
2. Check KCC topology generation:
   ```cmd
   repadmin /kcc
   ```

## Common Fixes

1. **Reset replication topology**:
   ```cmd
   repadmin /kcc
   ```

2. **Reinitialize replication** (for severe cases):
   ```cmd
   repadmin /replicate <destination_DC> <source_DC> <partition_DN> /full
   ```

3. **Demote and repromote** problematic DCs (last resort)

## Tools to Use

1. **Repadmin.exe** - Primary replication tool
2. **DCDiag.exe** - General DC diagnostics
3. **Active Directory Sites and Services** MMC
4. **Event Viewer** - Critical for error details
5. **Network Monitor/Wireshark** - For packet-level analysis

Would you like me to elaborate on any specific aspect of this troubleshooting process?

