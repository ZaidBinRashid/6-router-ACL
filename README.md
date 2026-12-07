# ACL Lab (6 Routers)

Six routers (R1-R6) connected through R5 and R6. An **Access Control List (ACL)** is used so that:

- R1 and R2 are **blocked** from R3 and R4
- R3 and R4 are **blocked** from R1 and R2

<img width="1579" height="934" alt="topology" src="https://github.com/user-attachments/assets/cd18c383-e7f6-43e7-9979-67556481c4fc" />

## What is an ACL?

An ACL is a list of **permit** and **deny** rules that a router checks against packets. It is used to filter traffic and control who can reach what in a network.

- Rules are checked **top to bottom**; the first match wins.
- Every ACL ends with an invisible **implicit deny any**, so add `permit any` if other traffic should still pass.
- An ACL does nothing until it is applied to an interface with `ip access-group` (in or out).

## Types of ACL

| Type     | Number range | Filters on                                 | Place it           |
|----------|--------------|--------------------------------------------|--------------------|
| Standard | 1-99         | Source IP only                             | Close to destination |
| Extended | 100-199      | Source, destination, protocol, port        | Close to source      |

## Syntax

**Standard ACL**
```
access-list <1-99> <permit|deny> <source-ip> <wildcard-mask>
```

**Extended ACL**
```
access-list <100-199> <permit|deny> <protocol> <source-ip> <wildcard> <destination-ip> <wildcard>
```

**Apply to an interface**
```
interface <interface>
 ip access-group <acl-number> <in|out>
```

## Wildcard Mask

A wildcard mask tells the router **which bits of the IP address to match** and which to ignore. It is the inverse of the subnet mask (e.g. 255.255.255.0 becomes 0.0.0.255).

- `0` = this bit **must match** the address
- `1` = this bit **can be anything** (ignored)

| Wildcard        | Meaning                                  | Example                                  |
|-----------------|------------------------------------------|------------------------------------------|
| 0.0.0.0         | Match one exact host                     | `201.1.1.5 0.0.0.0` (or `host 201.1.1.5`) |
| 0.0.0.255       | Match a whole /24 network                | `201.1.1.0 0.0.0.255` (201.1.1.0 - 201.1.1.255) |
| 0.0.255.255     | Match a whole /16 network                | `191.6.0.0 0.0.255.255`                  |
| 0.255.255.255   | Match a whole /8 network                 | `10.0.0.0 0.255.255.255`                 |
| 255.255.255.255 | Match any address                        | same as `any`                            |

Quick way to find it: **wildcard = 255.255.255.255 - subnet mask**.

## Example

Block the R3/R4 networks (201.1.1.0/24 and 202.2.2.0/24) from reaching R1 and R2, and allow everything else:

```
R5(config)# access-list 1 deny 201.1.1.0 0.0.0.255
R5(config)# access-list 1 deny 202.2.2.0 0.0.0.255
R5(config)# access-list 1 permit any
R5(config)# interface s1/0
R5(config-if)# ip access-group 1 out
```

The same idea, reversed, is used on R6 to block R1 and R2 from R3 and R4.

## Verify

```
show access-lists
show ip interface <interface>
ping <ip-address>
```

A blocked ping shows `U.U.U` (unreachable) or times out.

## Pros and Cons

| Pros                                  | Cons                                        |
|---------------------------------------|---------------------------------------------|
| Controls and filters network traffic  | Can be complex to manage in big networks    |
| Improves network security             | Wrong order or placement breaks connectivity |
| Saves bandwidth by dropping bad traffic | Extra CPU load on the router              |
| Built into the router, no extra cost  | Standard ACLs filter by source IP only      |
