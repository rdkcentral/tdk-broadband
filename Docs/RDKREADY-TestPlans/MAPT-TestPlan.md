# MAP-T Test Plan 

## Test Bed Configuration Requirements

- DUT: MAP-T-capable BPI4 running an RDK-B image and fully booted.
- Border Relay: configured to advertise the intended MAP rule to the BPI4 over
  DHCPv6, with upstream IPv4 connectivity to the test destination.
- WAN connection: BPI4 WAN connected to the IPv6 CE-to-BR network.
- LAN client: one Linux client connected to the BPI4 LAN for client-originated
  tests. Disable the client's Wi-Fi, VPN, and other alternate Internet paths;
  bind client traffic to its Ethernet interface.
- DUT tools: `dmcli`, `sysevent`, `ip`, `ping`, and `tcpdump`.
- Client tool: `ping`.

### New Test Bed Configuration Variables

| Variable name | Description / purpose | Value or source |
|---|---|---|
| `DUT_WAN_IF` | IPv6-facing WAN interface used for address checks and packet capture. | Populated by user (for example `erouter0`) |
| `LAN_CLIENT_IF` | Linux client interface connected to the BPI4 LAN; bind client pings to this interface. | Populated by user (for example `enx3460f9ce3288`) |
| `IPV4_TEST_DEST` | IPv4 destination used to validate MAP-T connectivity. | Populated by user (for example `8.8.8.8`) |
| `IPV6_TEST_DEST` | External native-IPv6 destination used to validate CE-to-BR IPv6 connectivity. | `google.com` (resolved with `ping6`) or another approved IPv6-only endpoint |

The MAP interface name is not a configured test-bed variable. After enabling
MAP-T, query `Device.MAP.Domain.1.Interface.Name` in the DUT script and use its
value in interface and route commands. 

## Test Case Count Summary

| Test subsection | Count |
|---|---:|
| Automatable tests | 8 |
| Advanced/Manual intervention tests | 11 |

## Test Subsections

### Automatable tests

---

# Test Case ID: MAPT-001
# Test Case Name: MAP-T Feature and Interface Readiness

# Objective

Verify that MAP-T is enabled, the BPI4 receives MAP parameters, and the MAP
translation interface and default route are ready.

# Preconditions

1. The lab prerequisites are met.
2. Record the initial value of `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable` so it can be restored after the
   test.

# Test Steps

## Step 1

DUT: Read and store the initial value of the MAP-T RFC. Set it to `true` if it
is `false`; setting it to `true` when already enabled leaves it enabled.

```
INITIAL_MAPT_RFC=$(dmcli eRT getv "Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable" | sed -n 's/.*value: *//p')
if [ "$INITIAL_MAPT_RFC" = "false" ]; then
    dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
fi
```

## Step 2

DUT: Wait for MAP-T configuration from the BR to be applied.

```
sleep 20
MAP_IF=$(dmcli eRT getv "Device.MAP.Domain.1.Interface.Name" | sed -n 's/.*value: *//p')
```

## Step 3

DUT: Confirm that `MAP_IF` is up and that the default route uses `MAP_IF`.

```
ip link show dev "$MAP_IF"
ip route | grep "^default dev $MAP_IF"
```

## Step 4

DUT: Confirm that the received transport mode is MAP-T.

```
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode
```

## Step 5

DUT: Confirm that the received MAP IPv4 address is non-empty and valid.

```
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapIpv4Address
```

## Step 6

DUT: Compare the received MAP IPv4 address with the corresponding sysevent
value.

```
sysevent get mapt_ip_address
```

## Step 7

DUT: Confirm that the received MAP ratio is non-zero and matches the sysevent
value.

```
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapRatio
sysevent get mapt_ratio
```

## Step 8

DUT: Restore `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable` to its initial value and wait for the state change
to complete.

```
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool $INITIAL_MAPT_RFC
sleep 20
```

# Expected Results

1. `MAP_IF` is up and the default route is through `MAP_IF` while MAP-T is enabled.
2. `Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode` is `MAPT`.
3. `Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapIpv4Address` contains a valid IPv4 address and matches
   `sysevent get mapt_ip_address`.
4. `Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapRatio` is non-zero and matches `sysevent get mapt_ratio`.
5. `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable` is restored to its initial value.

# Post Condition

1. The MAP-T RFC has its initial value.
2. Any value read from the BR during the test is treated as runtime data and is
   not left configured as a hard-coded test value.

---

# Test Case ID: MAPT-002
# Test Case Name: MAP-T Virtual Interface Data Model State on Enable Toggle

# Objective

Verify that the MAP-T VirtualInterface data model and interface state reflect
MAP-T being disabled and enabled.

# Preconditions

1. The lab prerequisites are met and the BR provides a MAP rule.
2. Record the initial value of `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable`.

# Test Steps

## Step 1

DUT: Read and store the initial MAP-T RFC value.

```
INITIAL_MAPT_RFC=$(dmcli eRT getv "Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable" | sed -n 's/.*value: *//p')
```

## Step 2

DUT: Disable MAP-T and allow the state change to complete.

```
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool false
sleep 20
```

## Step 3

DUT: Confirm that the VirtualInterface MAP-T enable value is `false` and its
status is `Down`.

```
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.EnableMAPT
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
```

## Step 4

DUT: Enable MAP-T and allow it to initialize.

```
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
sleep 20
MAP_IF=$(dmcli eRT getv "Device.MAP.Domain.1.Interface.Name" | sed -n 's/.*value: *//p')
```

## Step 5

DUT: Confirm that `MAP_IF` is up and that the default route uses `MAP_IF`.

```
ip link show dev "$MAP_IF"
ip route | grep "^default dev $MAP_IF"
```

## Step 6

DUT: Confirm that the VirtualInterface MAP-T enable value is `true` and its
status is `Up`.

```
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.EnableMAPT
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
```

## Step 7

DUT: Restore the initial MAP-T RFC value and wait for the state change to
complete.

```
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool $INITIAL_MAPT_RFC
sleep 20
```

# Expected Results

1. With MAP-T disabled, `Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.EnableMAPT` is `false` and `Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus` is
   `Down`.
2. With MAP-T enabled, `MAP_IF` is up, the default route uses `MAP_IF`,
   `Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.EnableMAPT` is `true`, and `Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus` is `Up`.
3. `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable` is restored to its initial value.

# Post Condition

1. The MAP-T RFC is restored to its initial value.
2. The VirtualInterface state is consistent with that restored RFC value after
   the DUT has had time to apply the change.

---

# Test Case ID: MAPT-003
# Test Case Name: BPI4-Originated IPv4 Traffic Translation

# Objective

Verify that an IPv4 ping originated on the BPI4 succeeds through MAP-T and
produces the corresponding translated IPv6 ICMP traffic on the IPv6 WAN.

# Preconditions

1. The lab prerequisites are met and the BR provides a MAP rule.
2. `DUT_WAN_IF` is the IPv6-facing WAN interface.
3. Record the initial value of `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable`.

# Test Steps

## Step 1

DUT: Read and store the initial MAP-T RFC value, then ensure MAP-T is enabled.

```
INITIAL_MAPT_RFC=$(dmcli eRT getv "Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable" | sed -n 's/.*value: *//p')
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
sleep 20
MAP_IF=$(dmcli eRT getv "Device.MAP.Domain.1.Interface.Name" | sed -n 's/.*value: *//p')
```

## Step 2

DUT: Confirm that MAP-T is active and the default route uses `MAP_IF`.

```
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode
ip link show dev "$MAP_IF"
ip route | grep "^default dev $MAP_IF"
```

## Step 3

DUT: Confirm IPv6-only WAN addressing and that the route toward the MAP DMR
uses `DUT_WAN_IF`. Populate `MAP_DMR` from the DHCPv6 value.

```
ip -4 addr show dev $DUT_WAN_IF
ip -6 addr show dev $DUT_WAN_IF
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.IPv4Address
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.IPv6Address
MAP_DMR=$(dmcli eRT getv "Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapBRPrefix" | sed -n 's/.*value: *//p')
ip -6 route get $MAP_DMR
```

## Step 4

DUT: Confirm that the IPv4 test destination routes through `MAP_IF`.

```
ip route get $IPV4_TEST_DEST | grep "dev $MAP_IF"
```

## Step 5

DUT: Read the actual DMR from `Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapBRPrefix`, start a capture on
`DUT_WAN_IF` using that prefix, and save the capture process ID.

```
tcpdump -ni $DUT_WAN_IF -nn -vv "ip6 and net $MAP_DMR and icmp6" > /tmp/mapt-erouter0.txt 2>&1 &
CAP_PID=$!
```

## Step 6

DUT: Ping the IPv4 test destination.

```
ping -c 5 $IPV4_TEST_DEST
```

## Step 7

DUT: Stop the capture, wait for it to finish, and inspect the captured packets.

```
kill -INT "$CAP_PID"
wait "$CAP_PID"
grep -E "$MAP_DMR|ICMP6|packets captured|received by filter|dropped by kernel" /tmp/mapt-erouter0.txt
```

## Step 8

DUT: Remove the capture file and restore the initial MAP-T RFC value.

```
rm -f /tmp/mapt-erouter0.txt
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool $INITIAL_MAPT_RFC
sleep 20
```

# Expected Results

1. MAP-T is active, the WAN has a valid IPv6 address and no IPv4 address, the
   default route uses `MAP_IF`, and the route to the IPv4 destination uses
   `MAP_IF`.
2. The BPI4 ping to `IPV4_TEST_DEST` succeeds.
3. The capture contains outbound ICMPv6 echo requests to an address inside
   `MAP_DMR` and corresponding inbound echo replies.
4. The capture reports no unexplained packet drops.
5. The initial MAP-T RFC value is restored and the capture file is removed.

# Post Condition

1. `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable` is restored to its initial value.
2. No background capture process or test capture file remains.

---

# Test Case ID: MAPT-004
# Test Case Name: LAN Client IPv4 Connectivity Through MAP-T

# Objective

Verify that an IPv4 ping from a LAN client succeeds through the BPI4 and that
the BPI4 sends the translated IPv6 packets toward the BR.

# Preconditions

1. The lab prerequisites are met.
2. `LAN_CLIENT_IF` identifies the client interface connected to the BPI4 LAN.
3. The client has an IPv4 address and can reach its BPI4 gateway.
4. Record the initial value of `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable`.

# Test Steps

## Step 1

DUT: Read and store the initial MAP-T RFC value, then ensure MAP-T is enabled.

```
INITIAL_MAPT_RFC=$(dmcli eRT getv "Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable" | sed -n 's/.*value: *//p')
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
sleep 20
MAP_IF=$(dmcli eRT getv "Device.MAP.Domain.1.Interface.Name" | sed -n 's/.*value: *//p')
```

## Step 2

DUT: Confirm MAP-T status, transport mode, interface, default route, and
IPv6-only WAN addressing.

```
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode
ip link show dev "$MAP_IF"
ip route | grep "^default dev $MAP_IF"
ip -4 addr show dev $DUT_WAN_IF
ip -6 addr show dev $DUT_WAN_IF
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.IPv4Address
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.IPv6Address
```

## Step 3

DUT: Read the actual DMR, verify the DMR route uses `DUT_WAN_IF`, and confirm
the IPv4 test destination routes through `MAP_IF`.

```
MAP_DMR=$(dmcli eRT getv "Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapBRPrefix" | sed -n 's/.*value: *//p')
ip -6 route get $MAP_DMR
ip route get $IPV4_TEST_DEST | grep "dev $MAP_IF"
```

## Step 4

DUT: Start a capture on `DUT_WAN_IF` using the actual DMR and save the capture
process ID.

```
tcpdump -ni $DUT_WAN_IF -nn -vv "ip6 and net $MAP_DMR and icmp6" > /tmp/mapt-erouter0.txt 2>&1 &
CAP_PID=$!
```

## Step 5

Client: Ping the IPv4 test destination through the client interface.

```
ping -I $LAN_CLIENT_IF -c 5 $IPV4_TEST_DEST
```

## Step 6

DUT: Stop the capture, wait for it to finish, and inspect the captured packets.

```
kill -INT "$CAP_PID"
wait "$CAP_PID"
grep -E "$MAP_DMR|ICMP6|packets captured|received by filter|dropped by kernel" /tmp/mapt-erouter0.txt
```

## Step 7

DUT: Remove the capture file and restore the initial MAP-T RFC value.

```
rm -f /tmp/mapt-erouter0.txt
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool $INITIAL_MAPT_RFC
sleep 20
```

# Expected Results

1. MAP-T is active, the default route uses `MAP_IF`, the DMR route uses
   `DUT_WAN_IF`, and the IPv4 destination route uses `MAP_IF`.
2. The LAN client ping succeeds with no packet loss.
3. The capture contains outbound ICMPv6 echo requests toward an address inside
   `MAP_DMR` and corresponding inbound echo replies.
4. The capture reports no unexplained packet drops.
5. The initial MAP-T RFC value is restored and the capture file is removed.

# Post Condition

1. `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable` is restored to its initial value.
2. The LAN client retains its normal network configuration.
3. No background capture process or test capture file remains.

---

# Test Case ID: MAPT-005
# Test Case Name: LAN Client IPv4 Connectivity Loss and Recovery on MAP-T Toggle

# Objective

Verify that a LAN client loses IPv4 Internet connectivity when MAP-T is
disabled and regains connectivity after MAP-T is enabled again.

# Preconditions

1. The lab prerequisites are met.
2. `LAN_CLIENT_IF` identifies the client interface connected to the BPI4 LAN.
3. Record the initial value of `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable`.

# Test Steps

## Step 1

DUT: Read and store the initial MAP-T RFC value, then ensure MAP-T is enabled.

```
INITIAL_MAPT_RFC=$(dmcli eRT getv "Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable" | sed -n 's/.*value: *//p')
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
sleep 20
MAP_IF=$(dmcli eRT getv "Device.MAP.Domain.1.Interface.Name" | sed -n 's/.*value: *//p')
```

## Step 2

Client: Confirm that IPv4 Internet connectivity succeeds while MAP-T is
enabled.

```
ping -I $LAN_CLIENT_IF -c 5 $IPV4_TEST_DEST
```

## Step 3

DUT: Disable MAP-T and wait for the state transition to complete.

```
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool false
sleep 20
```

## Step 4

DUT: Confirm that MAP-T is inactive, `MAP_IF` is absent, and there is no default
route through `MAP_IF`.

```
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode
if ip link show dev "$MAP_IF" >/dev/null 2>&1; then echo "FAIL: MAP interface remains"; else echo "PASS: MAP interface is absent"; fi
if ip route | grep -q "^default dev $MAP_IF"; then echo "FAIL: MAP-T default route remains"; else echo "PASS: no MAP-T default route"; fi
```

## Step 5

Client: Confirm that the IPv4 Internet ping fails while MAP-T is disabled.

```
ping -I $LAN_CLIENT_IF -c 3 $IPV4_TEST_DEST
```

## Step 6

DUT: Enable MAP-T and wait for it to initialize.

```
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
sleep 20
MAP_IF=$(dmcli eRT getv "Device.MAP.Domain.1.Interface.Name" | sed -n 's/.*value: *//p')
```

## Step 7

DUT: Confirm that MAP-T is active and `MAP_IF` is again the default route.

```
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode
ip link show dev "$MAP_IF"
ip route | grep "^default dev $MAP_IF"
```

## Step 8

Client: Confirm that IPv4 Internet connectivity has recovered.

```
ping -I $LAN_CLIENT_IF -c 5 $IPV4_TEST_DEST
```

## Step 9

DUT: Restore the initial MAP-T RFC value and wait for the state change to
complete.

```
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool $INITIAL_MAPT_RFC
sleep 20
```

# Expected Results

1. The client ping succeeds while MAP-T is enabled.
2. When MAP-T is disabled, `Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus` is `Down`, the MAP transport mode
   is no longer MAP-T, and the client ping fails.
3. After MAP-T is re-enabled, `MAP_IF` and the default route return and the
   client ping succeeds again.
4. `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable` is restored to its initial value.

# Post Condition

1. The MAP-T RFC is restored to its initial value.
2. The LAN client remains configured on its normal LAN interface.

---

# Test Case ID: MAPT-006
# Test Case Name: Received MAP Rule Matches Active NAT46 Configuration

# Objective

Verify that the MAP rule received from DHCPv6 matches the active NAT46
configuration.

# Preconditions

1. The lab prerequisites are met and the BR provides a MAP rule.
2. MAP-T is enabled and active.
3. Record the initial value of `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable`.

# Test Steps

## Step 1

DUT: Read and store the initial MAP-T RFC value, then ensure MAP-T is enabled.

```
INITIAL_MAPT_RFC=$(dmcli eRT getv "Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable" | sed -n 's/.*value: *//p')
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
sleep 20
MAP_IF=$(dmcli eRT getv "Device.MAP.Domain.1.Interface.Name" | sed -n 's/.*value: *//p')
```

## Step 2

DUT: Confirm MAP-T is active and that the default route uses `MAP_IF`.

```
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode
ip link show dev "$MAP_IF"
ip route | grep "^default dev $MAP_IF"
```

## Step 3

DUT: Read the DHCPv6 DMR/BR prefix and compare it with the NAT46 remote IPv6
prefix.

```
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapBRPrefix
cat /proc/net/nat46/control | grep -o 'remote.v6 [^ ]*'
```

## Step 4

DUT: Read the DHCPv6 IPv4 rule prefix and compare its network address with
`local.v4` in the active NAT46 configuration. The NAT46 value may include a
prefix length that is not present in the DHCPv6 data-model value.

```
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapRuleIPv4Prefix
cat /proc/net/nat46/control | grep -o 'local.v4 [^ ]*'
```

## Step 5

DUT: Read the DHCPv6 IPv6 rule prefix and compare it with `local.v6` in the
active NAT46 configuration.

```
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapRuleIPv6Prefix
cat /proc/net/nat46/control | grep -o 'local.v6 [^ ]*'
```

## Step 6

DUT: Compare the received EA length with the active NAT46 EA length.

```
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapEALen
cat /proc/net/nat46/control | grep -o 'local.ea-len [^ ]*'
```

## Step 7

DUT: Compare the received PSID offset with the active NAT46 PSID offset.

```
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapPSIDOffset
cat /proc/net/nat46/control | grep -o 'local.psid-offset [^ ]*'
```

## Step 8

DUT: Restore the initial MAP-T RFC value and wait for the state change to
complete.

```
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool $INITIAL_MAPT_RFC
sleep 20
```

# Expected Results

1. MAP-T is active and the default route uses `MAP_IF` during comparison.
2. The DHCPv6 BR prefix matches NAT46 `remote.v6`.
3. The IPv4 network address in the DHCPv6 rule matches the network address in
   NAT46 `local.v4`; compare the prefix length separately if present.
4. The DHCPv6 IPv6 rule prefix matches NAT46 `local.v6`.
5. The DHCPv6 EA length and PSID offset match NAT46 `local.ea-len` and
   `local.psid-offset`, respectively.
6. The initial MAP-T RFC value is restored.

# Post Condition

1. `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable` is restored to its initial value.
2. The received DHCPv6 rule and active NAT46 configuration are not modified by
   the test.

---

# Test Case ID: MAPT-007
# Test Case Name: BPI4-Originated IPv4 Ping Failure and Recovery on MAP-T Toggle

# Objective

Verify that an IPv4 ping originated on the BPI4 succeeds through MAP-T, fails
when MAP-T is disabled, and succeeds again after MAP-T is restored.

# Preconditions

1. The lab prerequisites are met and the BR provides a MAP rule.
2. `DUT_WAN_IF` is the IPv6-facing WAN interface.
3. Record the initial value of `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable`.

# Test Steps

## Step 1

DUT: Read and store the initial MAP-T RFC value, then ensure MAP-T is enabled.

```
INITIAL_MAPT_RFC=$(dmcli eRT getv "Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable" | sed -n 's/.*value: *//p')
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
sleep 20
MAP_IF=$(dmcli eRT getv "Device.MAP.Domain.1.Interface.Name" | sed -n 's/.*value: *//p')
```

## Step 2

DUT: Confirm MAP-T is active, `MAP_IF` is up, and the default route uses `MAP_IF`.

```
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode
ip link show dev "$MAP_IF"
ip route | grep "^default dev $MAP_IF"
```

## Step 3

DUT: Confirm IPv6-only WAN addressing and that the route to the actual MAP DMR
uses `DUT_WAN_IF`. Populate `MAP_DMR` from the DHCPv6 value.

```
ip -4 addr show dev $DUT_WAN_IF
ip -6 addr show dev $DUT_WAN_IF
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.IPv4Address
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.IP.IPv6Address
MAP_DMR=$(dmcli eRT getv "Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapBRPrefix" | sed -n 's/.*value: *//p')
ip -6 route get $MAP_DMR
```

## Step 4

DUT: Confirm that the IPv4 test destination routes through `MAP_IF`, then ping
it while MAP-T is enabled.

```
ip route get $IPV4_TEST_DEST | grep "dev $MAP_IF"
ping -c 5 $IPV4_TEST_DEST
```

## Step 5

DUT: Start a capture on `DUT_WAN_IF` using the actual DMR, ping the IPv4
destination, then stop and inspect the capture.

```
tcpdump -ni $DUT_WAN_IF -nn -vv "ip6 and net $MAP_DMR and icmp6" > /tmp/mapt-erouter0.txt 2>&1 &
CAP_PID=$!
ping -c 5 $IPV4_TEST_DEST
kill -INT "$CAP_PID"
wait "$CAP_PID"
grep -E "$MAP_DMR|ICMP6|packets captured|received by filter|dropped by kernel" /tmp/mapt-erouter0.txt
```

## Step 6

DUT: Disable MAP-T and allow the state change to complete.

```
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool false
sleep 20
```

## Step 7

DUT: Confirm that `MAP_IF` and its default route are no longer active.

```
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
if ip link show dev "$MAP_IF" >/dev/null 2>&1; then echo "FAIL: MAP interface remains"; else echo "PASS: MAP interface is absent"; fi
if ip route | grep -q "^default dev $MAP_IF"; then echo "FAIL: MAP-T default route remains"; else echo "PASS: no MAP-T default route"; fi
```

## Step 8

DUT: Ping the IPv4 destination while MAP-T is disabled.

```
ping -c 3 $IPV4_TEST_DEST
```

## Step 9

DUT: Re-enable MAP-T, wait for it to initialize, and confirm the MAP-T route
has returned.

```
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
sleep 20
MAP_IF=$(dmcli eRT getv "Device.MAP.Domain.1.Interface.Name" | sed -n 's/.*value: *//p')
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
ip link show dev "$MAP_IF"
ip route | grep "^default dev $MAP_IF"
```

## Step 10

DUT: Ping the IPv4 destination again and confirm recovery.

```
ping -c 5 $IPV4_TEST_DEST
```

## Step 11

DUT: Remove the capture file and restore the initial MAP-T RFC value.

```
rm -f /tmp/mapt-erouter0.txt
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool $INITIAL_MAPT_RFC
sleep 20
```

# Expected Results

1. With MAP-T enabled, the BPI4 ping succeeds and the capture contains
   outbound ICMPv6 echo requests toward an address inside `MAP_DMR` and
   corresponding inbound echo replies.
2. With MAP-T disabled, `MAP_IF` and the MAP-T default route are absent and the
   BPI4 ping fails.
3. After MAP-T is re-enabled, `MAP_IF` and the default route return and the
   BPI4 ping succeeds again.
4. `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable` is restored to its initial value and the capture file is
   removed.

# Post Condition

1. `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable` is restored to its initial value.
2. No background capture process or test capture file remains.

---

# Test Case ID: MAPT-008
# Test Case Name: MAP Domain Table Updates Correctly When MAP-T RFC Is Enabled

# Objective

Verify that the `Device.MAP.Domain` table reports the disabled state when the
MAP-T RFC is disabled and is populated with the active MAP-T configuration
when the RFC is enabled.

# Preconditions

1. The test bed prerequisites are met and the BR advertises a valid MAP rule
   through DHCPv6.
2. Record the initial value of
   `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable`.

# Test Steps

## Step 1

DUT: Read and store the initial MAP-T RFC value. If it is enabled, disable it
to establish the disabled state for this test. Wait for the transition to
complete.

```
INITIAL_MAPT_RFC=$(dmcli eRT getv "Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable" | sed -n 's/.*value: *//p')
if [ "$INITIAL_MAPT_RFC" = "true" ]; then
    dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool false
fi
sleep 10
```

## Step 2

DUT: Confirm that there is one MAP Domain table entry.

```
dmcli eRT getv Device.MAP.DomainNumberOfEntries
```

## Step 3

DUT: Confirm that the first MAP Domain entry is disabled, has status
`DISABLED`, and has an empty interface name.

```
dmcli eRT getv Device.MAP.Domain.1.Enable
dmcli eRT getv Device.MAP.Domain.1.Status
dmcli eRT getv Device.MAP.Domain.1.Interface.Name
```

## Step 4

DUT: Enable the MAP-T RFC and wait for MAP-T configuration to be applied.

```
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
sleep 10
```

## Step 5

DUT: Confirm that the first MAP Domain entry is enabled and has status
`ENABLED`. Read the interface name from the DM; this is the runtime MAP
interface name used by interface and route checks elsewhere in the plan.

```
dmcli eRT getv Device.MAP.Domain.1.Enable
dmcli eRT getv Device.MAP.Domain.1.Status
MAP_IF=$(dmcli eRT getv "Device.MAP.Domain.1.Interface.Name" | sed -n 's/.*value: *//p')
printf 'MAP interface: %s\n' "$MAP_IF"
```

## Step 6

DUT: Confirm that the MAP Domain transport mode is `TRANSLATION`.

```
dmcli eRT getv Device.MAP.Domain.1.TransportMode
```

## Step 7

DUT: Compare the MAP Domain BR IPv6 prefix with the prefix received by the
DHCPv6 client.

```
dmcli eRT getv Device.MAP.Domain.1.BRIPv6Prefix
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapBRPrefix
```

## Step 8

DUT: Confirm that the MAP Domain has one rule entry. If the count is not `1`,
record a failure and do not read Rule.1; if it is `1`, continue with Steps 9
and 10.

```
dmcli eRT getv Device.MAP.Domain.1.RuleNumberOfEntries
```

## Step 9

DUT: If `RuleNumberOfEntries` is `1`, compare the MAP Domain IPv6 rule prefix
with the IPv6 rule prefix received by DHCPv6.

```
dmcli eRT getv Device.MAP.Domain.1.Rule.1.IPv6Prefix
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapRuleIPv6Prefix
```

## Step 10

DUT: If `RuleNumberOfEntries` is `1`, compare the MAP Domain IPv4 rule prefix
with the IPv4 rule prefix received by DHCPv6.

```
dmcli eRT getv Device.MAP.Domain.1.Rule.1.IPv4Prefix
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapRuleIPv4Prefix
```

## Step 11

DUT: Restore the initial MAP-T RFC value and wait for the state transition to
complete.

```
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool $INITIAL_MAPT_RFC
sleep 10
```

# Expected Results

1. `Device.MAP.DomainNumberOfEntries` is `1`.
2. With the MAP-T RFC disabled,
   `Device.MAP.Domain.1.Enable` is `false`,
   `Device.MAP.Domain.1.Status` is `DISABLED`, and
   `Device.MAP.Domain.1.Interface.Name` is empty.
3. With the MAP-T RFC enabled,
   `Device.MAP.Domain.1.Enable` is `true`,
   `Device.MAP.Domain.1.Status` is `ENABLED`, and
   `Device.MAP.Domain.1.TransportMode` is `TRANSLATION`.
4. `Device.MAP.Domain.1.Interface.Name` contains the runtime MAP interface
   name.
5. `Device.MAP.Domain.1.BRIPv6Prefix` matches
   `Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapBRPrefix`.
6. `Device.MAP.Domain.1.RuleNumberOfEntries` is `1`.
7. When the rule entry count is `1`,
   `Device.MAP.Domain.1.Rule.1.IPv6Prefix` matches
   `Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapRuleIPv6Prefix`, and
   `Device.MAP.Domain.1.Rule.1.IPv4Prefix` matches
   `Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapRuleIPv4Prefix`.
8. The MAP-T RFC is restored to its initial value.

# Post Condition

1. `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable` is restored
   to its initial value.
2. No MAP Domain or DHCPv6 rule values are modified by the test.

---

### Advanced Tests

These tests require manual BR or DHCPv6-server intervention and/or RBUS event
subscription. They are not part of the eight automatable cases above.

Before starting these cases, add native IPv6 reachability to the prerequisites:

1. The BR has IPv6 connectivity to an external IPv6 network.
2. The BPI4 has a valid global IPv6 address on `DUT_WAN_IF` and can reach the
   BR over that link.
3. `ping6 google.com` or `ping -6 google.com` succeeds from the BPI4 and, when
   applicable, from the LAN client.
4. The BR, DHCPv6 server, and test-controller changes are reversible and the
   original MAP-T rule is recorded before the test.

---

# Test Case ID: MAPT-A001
# Test Case Name: BPI4 Native IPv6 Ping6 Google.com Connectivity

# Objective

Confirm that external native IPv6 connectivity is available between the BPI4,
BR, and upstream IPv6 network without relying on MAP-T IPv4 translation.

# Preconditions

1. MAP-T may be enabled or disabled for this test, but the CE-to-BR IPv6 WAN
   route must be working.
2. External IPv6 connectivity is available on the BR and upstream network.
3. `DUT_WAN_IF` is the IPv6-facing WAN interface.

# Test Steps

## Step 1

DUT: Confirm that `erouter0` or `DUT_WAN_IF` has a global IPv6 address and no
IPv4 address:

```sh
ip -4 addr show dev $DUT_WAN_IF
ip -6 addr show dev $DUT_WAN_IF
```

## Step 2

DUT: Ping Google's IPv6 service from the BPI4:

```sh
ping6 -c 5 google.com
```

If `ping6` is unavailable, use:

```sh
ping -6 -c 5 google.com
```

## Step 3

DUT: Confirm the route exits through `DUT_WAN_IF`:

```sh
ip -6 route get google.com
```

# Expected Results

1. `DUT_WAN_IF` has a global IPv6 address and no IPv4 address.
2. Native IPv6 ping to `google.com` receives replies.
3. The route to the destination uses `DUT_WAN_IF` and the BR path.

# Post Condition

Leave native IPv6 routing unchanged unless another advanced test requires
configuration changes.

---

# Test Case ID: MAPT-A002
# Test Case Name: BPI4 Native IPv6 Ping6 Continuity Across MAP-T Toggle

# Objective

Verify that native IPv6 ping6 connectivity from the BPI4 remains available
while MAP-T is disabled and re-enabled.

# Preconditions

1. External IPv6 connectivity is working from the BPI4 to the BR and upstream.
2. Record the initial RFC value and restore it after the test.

# Test Steps

## Step 1

DUT: Record the current RFC value and ensure MAP-T is enabled:

```sh
INITIAL_MAPT_RFC=$(dmcli eRT getv "Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable" | sed -n 's/.*value: *//p')
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
sleep 20
ping6 -c 5 google.com
```

## Step 2

DUT: Disable MAP-T, wait for teardown, and repeat ping6:

```sh
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool false
sleep 20
ping6 -c 5 google.com
```

## Step 3

DUT: Re-enable MAP-T and verify native IPv6 connectivity again:

```sh
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
sleep 20
ping6 -c 5 google.com
```

## Step 4

DUT: Restore the initial RFC value:

```sh
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool $INITIAL_MAPT_RFC
sleep 20
```

# Expected Results

1. Native IPv6 ping6 succeeds before MAP-T is disabled.
2. Ping6 continues to succeed with MAP-T disabled, proving the native IPv6 WAN
   path is independent of MAP-T.
3. Ping6 succeeds after MAP-T is restored.

# Post Condition

Restore the original RFC value and native IPv6 route state.

---

# Test Case ID: MAPT-A003
# Test Case Name: LAN Client Native IPv6 Ping6 Google.com Connectivity

# Objective

Confirm that the LAN client has native IPv6 Internet connectivity through the
BPI4 and BR without using MAP-T.

# Preconditions

1. External native IPv6 connectivity is available between BPI4 and BR.
2. `LAN_CLIENT_IF` has an IPv6 address and a route through the BPI4.

# Test Steps

## Step 1

Client: Confirm the LAN interface has IPv6 addressing:

```sh
ip -6 addr show dev $LAN_CLIENT_IF
ip -6 route show dev $LAN_CLIENT_IF
```

## Step 2

Client: Ping Google over native IPv6:

```sh
ping6 -I $LAN_CLIENT_IF -c 5 google.com
```

Or use:

```sh
ping -6 -I $LAN_CLIENT_IF -c 5 google.com
```

# Expected Results

1. The client has an IPv6 address and default route.
2. Native IPv6 ping6 replies are received.

# Post Condition

No LAN or WAN addressing changes are made by this test.

---

# Test Case ID: MAPT-A004
# Test Case Name: LAN Client Native IPv6 Ping6 Continuity Across MAP-T Toggle

# Objective

Verify that native IPv6 ping6 from the LAN client remains successful while
MAP-T is disabled and re-enabled.

# Preconditions

1. Native IPv6 connectivity is working end-to-end.
2. `LAN_CLIENT_IF` is the only test-client interface used for the test.
3. Record and restore the initial RFC value.

# Test Steps

## Step 1

DUT: Ensure MAP-T is enabled:

```sh
INITIAL_MAPT_RFC=$(dmcli eRT getv "Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable" | sed -n 's/.*value: *//p')
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
sleep 20
```

## Step 2

Client: Verify native IPv6 ping6 before the toggle:

```sh
ping6 -I $LAN_CLIENT_IF -c 5 google.com
```

## Step 3

DUT: Disable MAP-T and wait for teardown:

```sh
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool false
sleep 20
```

## Step 4

Client: Repeat the native IPv6 ping6:

```sh
ping6 -I $LAN_CLIENT_IF -c 5 google.com
```

## Step 5

DUT: Restore MAP-T:

```sh
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool true
sleep 20
```

## Step 6

Client: Repeat the native IPv6 ping6 after restoration:

```sh
ping6 -I $LAN_CLIENT_IF -c 5 google.com
```

## Step 7

DUT: Restore the initial RFC value:

```sh
dmcli eRT setv Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.MAP-T.Enable bool $INITIAL_MAPT_RFC
sleep 20
```

# Expected Results

1. Native IPv6 ping6 succeeds before, during, and after the MAP-T toggle.
2. Disabling or enabling MAP-T does not remove native LAN IPv6 addressing or
   routes.

# Post Condition

Restore the original RFC setting and verify normal LAN IPv6 routing remains.

---

# Test Case ID: MAPT-A005
# Test Case Name: Valid DHCPv6 Option 95 Rule Provisioning

# Objective

Manually verify that a valid MAP-T Option 95 rule delivered by DHCPv6 is parsed
and applied consistently on the BPI4 and BR.

# Preconditions

1. External IPv6 connectivity is available between BPI4 and BR.
2. MAP-T is enabled on the BPI4.
3. The BR/DHCPv6 server administrator can read and, if required, change the
   server-provided MAP rule.
4. Record the existing server rule and BR Jool rule before testing.

# Test Steps

## Step 1

BR/DHCPv6 server: Configure the valid MAP-T rule and ensure Option 95 is offered
on the CE-facing DHCPv6 exchange.

## Step 2

DUT: Force a fresh DHCPv6 acquisition using the approved method for this image:

```sh
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool false
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool true
```

## Step 3

DUT: Read all received MAP fields:

```sh
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapBRPrefix
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapRuleIPv4Prefix
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapRuleIPv6Prefix
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapEALen
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapPSIDOffset
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapPSIDLen
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapPSID
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapRatio
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapIsFMR
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapIpv4Address
```

## Step 4

DUT: Compare the effective NAT46 configuration:

```sh
grep -E 'local\.v4|local\.v6|local\.ea-len|local\.psid-offset|remote\.v6|style' /proc/net/nat46/control
sysevent get mapt_ip_address
sysevent get mapt_ratio
```

## Step 5

BR: Display the Jool rule and record the instance:

```sh
sudo jool_mapt -i BR fmrt display
sudo jool_mapt instance display
```

# Expected Results

1. DHCPv6 reports `MapTransportMode=MAPT` and valid Map* fields.
2. NAT46 values match the received rule.
3. The BR Jool rule prefixes and EA/PSID parameters match the provisioned rule.
4. The MAP IPv4 address and ratio match sysevent values.

# Post Condition

Restore the original DHCPv6/BR rule if the test changed it.

---

# Test Case ID: MAPT-A006
# Test Case Name: Changed MAP-T Rule on DHCPv6 Renew

# Objective

Verify that changing the server-provided MAP-T rule and triggering a renew
updates the BPI4 received-option values without stale-rule retention.

# Preconditions

1. External IPv6 connectivity is available.
2. A valid baseline rule is provisioned and recorded.
3. The DHCPv6 server can deliver a different valid MAP-T rule on renew and the
   BR/Jool rule is changed consistently.

# Test Steps

## Step 1

DUT: Record the baseline received MAP fields and MAP status.

```sh
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
```

## Step 2

BR/DHCPv6 server: Apply a different valid MAP-T rule and the matching BR rule.

## Step 3

DUT: Trigger a renew using the approved mechanism for this image.

```sh
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool false
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool true
```

## Step 4

DUT: Read the received rule and effective NAT46 state again:

```sh
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.
cat /proc/net/nat46/control
ping6 -c 3 google.com
```

## Step 5

BR: Confirm the updated Jool rule:

```sh
sudo jool_mapt -i BR fmrt display
```

# Expected Results

1. The renewed BPI4 Map* fields match the newly provisioned rule.
2. NAT46 and Jool use the same new rule.
3. No stale baseline values remain.
4. Native IPv6 connectivity remains available.

# Post Condition

Restore the original DHCPv6 and BR rules.

---

# Test Case ID: MAPT-A007
# Test Case Name: Malformed Option 95 Payload Is Safely Rejected

# Objective

Verify that an invalid/non-hex Option 95 payload does not break native IPv6
connectivity or activate stale MAP-T state.

# Preconditions

1. External IPv6 connectivity is working.
2. A valid baseline MAP-T rule is recorded for restoration.
3. The DHCPv6 server can be configured to send an invalid Option 95 payload.

# Test Steps

## Step 1

BR/DHCPv6 server: Configure Option 95 with invalid or non-hex content.

## Step 2

DUT: Trigger a lease reacquisition and verify IPv6 WAN status:

```sh
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool false
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool true
ip -6 route show default
ping6 -c 3 google.com
```

## Step 3

DUT: Check that MAP-T state is not active and stale values are absent:

```sh
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapEALen
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapIpv4Address
```

# Expected Results

1. Native IPv6 connectivity remains available.
2. MAPTStatus is Down and MapTransportMode is NONE or platform-equivalent.
3. Invalid rule fields do not activate MAP-T or leave stale values.

# Post Condition

Restore the original valid DHCPv6 and BR rule.

---

# Test Case ID: MAPT-A008
# Test Case Name: Truncated Option 95 TLVs Are Safely Rejected

# Objective

Verify that truncated or inconsistent TLVs in Option 95 do not crash the DHCPv6
client or destabilize the IPv6 WAN.

# Preconditions

1. External IPv6 connectivity is working.
2. The DHCPv6 server can send a payload with truncated or inconsistent length
   fields.

# Test Steps

## Step 1

BR/DHCPv6 server: Configure an Option 95 payload with truncated or inconsistent
TLV lengths.

## Step 2

DUT: Capture the exchange and force reacquisition:

```sh
tcpdump -ni $DUT_WAN_IF -nn -w /tmp/mapt-malformed-option95.pcap 'udp and (port 546 or port 547)' &
CAP_PID=$!
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool false
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool true
sleep 20
kill -INT "$CAP_PID"
wait "$CAP_PID"
```

## Step 3

DUT: Verify IPv6 connectivity and inactive MAP-T state:

```sh
ping6 -c 3 google.com
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode
```

## Step 4

DUT: Optionally inspect the capture on a test controller:

```sh
scp root@$DUT_IP:/tmp/mapt-malformed-option95.pcap .
tshark -r mapt-malformed-option95.pcap -Y 'dhcpv6.option.code == 95'
```

# Expected Results

1. IPv6 WAN ping6 remains available.
2. Truncated TLVs do not crash or destabilize the BPI4.
3. MAP-T remains inactive with no stale rule state.

# Post Condition

Remove the capture file and restore the valid server rule.

---

# Test Case ID: MAPT-A009
# Test Case Name: Semantically Invalid MAP Rule Is Rejected

# Objective

Verify that a syntactically valid but semantically inconsistent MAP rule does
not activate MAP-T, while native IPv6 connectivity remains available.

# Preconditions

1. External IPv6 connectivity is working.
2. The DHCPv6 server can send a semantically invalid rule, for example one with
   inconsistent EA-bits or derived MAP parameters.
3. A valid rule is available for recovery.

# Test Steps

## Step 1

BR/DHCPv6 server: Configure the semantically invalid MAP-T Option 95 rule.

## Step 2

DUT: Reacquire a lease and verify MAP-T remains inactive:

```sh
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool false
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool true
sleep 20
ping6 -c 3 google.com
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode
```

## Step 3

DUT: Review validation logs:

```sh
logread | grep -i 'MAP-T\|MAPT\|EA-bits'
```

## Step 4

BR/DHCPv6 server: Restore a valid rule.

## Step 5

DUT: Reacquire the lease and verify recovery:

```sh
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool false
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool true
sleep 20
dmcli eRT getv Device.X_RDK_WanManager.Interface.1.VirtualInterface.1.MAP.MAPTStatus
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode
ping6 -c 3 google.com
```

# Expected Results

1. The invalid rule does not activate MAP-T.
2. Native IPv6 connectivity remains available.
3. Restoring a valid rule restores MAP-T activation.

# Post Condition

Restore the original valid DHCPv6 and BR/Jool rule.

---

# Test Case ID: MAPT-A010
# Test Case Name: RBUS DHCPv6 Lease-Bind Event on Initial Option 95 Bind

# Objective

Verify that a DHCPv6 initial bind containing a valid Option 95 publishes an
RBUS event for the active DHCPv6 client.

# Preconditions

1. External IPv6 connectivity is working.
2. A valid Option 95 rule is offered to the BPI4.
3. `rbuscli` is available on the BPI4.

# Test Steps

## Step 1

DUT: Identify the active DHCPv6 client instance:

```sh
dmcli eRT getnames Device.DHCPv6.Client.
dmcli eRT getv Device.DHCPv6.Client.1.Interface
```

## Step 2

DUT: Subscribe to the DHCPv6 event and save output:

```sh
timeout 120 rbuscli sub Device.DHCPv6.Client.1.Events | tee /tmp/mapt-rbus-bind.txt
```

Run the following in a second shell because the subscription remains active.

## Step 3

DUT: Trigger a fresh bind:

```sh
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool false
dmcli eRT setv Device.DHCPv6.Client.1.Enable bool true
```

## Step 4

DUT: Read and correlate the event:

```sh
grep -E 'IfName|MsgType' /tmp/mapt-rbus-bind.txt
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.MapTransportMode
```

# Expected Results

1. The RBUS event includes `IfName` for the active WAN interface.
2. `MsgType` indicates a lease/bind update (`3` in the low-level plan).
3. The received transport mode is `MAPT` after the bind.

# Post Condition

Stop the subscription and remove the temporary event file.

---

# Test Case ID: MAPT-A011
# Test Case Name: RBUS DHCPv6 Renew Event on Changed Option 95 Rule

# Objective

Verify that a changed MAP-T Option 95 rule received during renew publishes an
RBUS renew event and updates the BPI4 received-option values.

# Preconditions

1. External IPv6 connectivity is working.
2. The BR/DHCPv6 server can change the valid MAP-T rule and trigger a renew.
3. `rbuscli` is available on the BPI4.

# Test Steps

## Step 1

DUT: Record baseline Map* fields and subscribe to renew events:

```sh
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.
timeout 300 rbuscli sub Device.DHCPv6.Client.1.Events | tee /tmp/mapt-rbus-renew.txt
```

## Step 2

BR/DHCPv6 server: Apply a changed valid MAP-T rule and trigger/allow the renew.

## Step 3

DUT: Read the updated Map* fields:

```sh
dmcli eRT getv Device.DHCPv6.Client.1.X_RDKCENTRAL-COM_RcvOption.
grep -E 'IfName|MsgType' /tmp/mapt-rbus-renew.txt
```

## Step 4

DUT: Verify native IPv6 connectivity:

```sh
ping6 -c 3 google.com
```

# Expected Results

1. The RBUS renew event includes the active `IfName` and renew `MsgType` (`5`).
2. The DHCPv6 received-option fields reflect the changed valid rule.
3. No stale pre-renew rule values remain.
4. Native IPv6 ping6 remains successful.

# Post Condition

Restore the original DHCPv6/BR rule and remove temporary event files.
