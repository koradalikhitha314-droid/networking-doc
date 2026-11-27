## Root Guard

Root Guard is an STP protection feature used to prevent an unexpected switch from becoming the Root Bridge in our network.

Suppose our network has a particular switch selected as the Root Bridge. When we connect our network to another Layer 2 network, switches from that network may send superior BPDUs.

If we accept those superior BPDUs, our Root Bridge selection may change.

To prevent this, we use Root Guard.

### How Root Guard Works

Suppose SW1 is our intended Root Bridge and SW2 is connected to another network through SW3.

If SW3 sends a superior BPDU to SW2 on a Root Guard-enabled interface:

1. SW2 detects the superior BPDU.
2. The interface enters the root-inconsistent state.
3. The interface stops forwarding normal data traffic.
4. The superior BPDU is not accepted for changing the Root Bridge selection.
5. When superior BPDUs stop arriving, the port automatically recovers through normal STP processing.

### Important Points

- Root Guard blocks the port only when it receives a superior BPDU.
- It does not block all BPDUs from the connected switch.
- Normal BPDUs can still be processed.
- Normal data traffic, such as ARP and IP packets, can pass while the port is operating normally.
- If the port enters root-inconsistent state, normal data traffic cannot pass through that port.
- The port automatically recovers when the superior BPDU condition disappears.
- Root Guard does not require manual recovery using shutdown and no shutdown.

### Configuration

Root Guard is configured on a specific interface where we do not want another switch to influence the Root Bridge selection.

```text
SW2(config)# interface gigabitEthernet 0/2
SW2(config-if)# spanning-tree guard root
```

To disable Root Guard:

```text
SW2(config)# interface gigabitEthernet 0/2
SW2(config-if)# no spanning-tree guard root
```

### Why Is There No Global Command?

Root Guard is configured on individual interfaces because we only need to protect selected network connections.

We do not want to apply Root Guard to every port in the network.

### Verification Commands

```text
SW2# show spanning-tree
SW2# show spanning-tree inconsistentports
```

