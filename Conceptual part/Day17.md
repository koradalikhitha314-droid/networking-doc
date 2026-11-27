## PortFast

PortFast is an STP feature used on ports connected to end devices such as PCs, laptops and printers.

Normally, in traditional STP, a port goes through Listening and Learning states before reaching Forwarding. This causes a delay when a device connects to the network.

PortFast allows the port to move directly to the Forwarding state, skipping the Listening and Learning states.

**Why do we use PortFast?**

End devices do not normally participate in STP or create Layer 2 switching loops. So, there is no need to wait for the normal STP transition delay when connecting them.

**Important:** PortFast should be enabled only on ports connected to end devices. Enabling it on switch-to-switch links can create Layer 2 loops because the port starts forwarding without waiting for STP to detect a redundant path.

**Configuration**

To enable PortFast on a specific interface:

```text

Switch(config)# interface fastEthernet 0/1
Switch(config-if)# spanning-tree portfast
```

To enable PortFast globally on access ports:

```text
Switch(config)# spanning-tree portfast default
```

## BPDU Guard

BPDU Guard is a protection feature used along with PortFast.

A PortFast-enabled port is expected to connect to an end device. Normally, it should not receive BPDUs from another switch.

Suppose a PC is connected to a PortFast-enabled port. Later, someone replaces that PC with another switch.

The newly connected switch starts sending BPDUs. When BPDU Guard detects an incoming BPDU, it immediately places the interface into the **error-disabled** state.

This prevents an unexpected switch from participating in the STP topology through an edge port.

**Configuration**

To enable BPDU Guard on a specific interface:

```text
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# spanning-tree bpduguard enable
```

To enable BPDU Guard globally on PortFast-enabled ports:

```text
Switch(config)# spanning-tree portfast bpduguard default
```

## PortFast vs BPDU Guard

- PortFast allows an end-device port to move directly to Forwarding.
- BPDU Guard protects that port by shutting it down if it receives a BPDU.
- PortFast improves connectivity speed.
- BPDU Guard protects the network against unexpected switches and possible loops.

## Error-Disabled State

When BPDU Guard detects a BPDU, the interface enters the error-disabled state.

This is not an STP port state. It is a condition in which the switch disables the interface because of a protection violation.

After fixing the cause, we can manually recover the interface:

```text
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# shutdown
Switch(config-if)# no shutdown
```

## Verification Commands

```text
Switch# show spanning-tree
Switch# show spanning-tree interface fastEthernet 0/1
Switch# show interfaces status
Switch# show running-config
```

## BPDU Filter

BPDU Filter is an STP feature that prevents a switch port from sending or receiving BPDUs.

Switches exchange BPDUs to maintain the STP topology. End devices such as PCs normally do not participate in STP and ignore BPDUs.

We can use BPDU Filter to prevent BPDUs from being sent or received on ports connected to end devices.

There are two ways to enable BPDU Filter:

### 1. Interface-Level BPDU Filter

We can enable BPDU Filter on a specific interface using:

```text
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# spanning-tree bpdufilter enable
```

This prevents the interface from both sending and receiving BPDUs.

**Important:** This is risky because STP cannot protect this interface from Layer 2 loops. It effectively disables STP protection on that port.

To disable BPDU Filter on a specific interface:

```text
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# spanning-tree bpdufilter disable
```

### 2. Global BPDU Filter

We can enable BPDU Filter globally on all operational PortFast-enabled ports using:

```text
Switch(config)# spanning-tree portfast bpdufilter default
```

This works differently from interface-level BPDU Filter.

- It applies only to ports that are in an operational PortFast state.
- When the port comes up, it sends a few BPDUs initially.
- After that, it starts filtering BPDUs.
- If the port receives a BPDU, BPDU filtering is disabled on that port.
- The port loses its operational PortFast status and participates in normal STP operation again.

To disable global BPDU Filter:

```text
Switch(config)# no spanning-tree portfast bpdufilter default
```

