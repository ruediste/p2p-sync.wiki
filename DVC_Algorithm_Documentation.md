# Dynamic Vector Clocks (DVC) Algorithm Documentation

## 1. Overview

Dynamic Vector Clocks (DVC) extend traditional vector clocks to support systems where the number of processes (or peers) is unbounded and not known in advance. By allowing the clock structure to dynamically grow as new peers are discovered, the algorithm provides a reliable mechanism for tracing causal dependencies and attaining a consistent global view in decentralized peer-to-peer applications.

Based on T. Landes, "Dynamic Vector Clocks for Consistent Ordering of Events in Dynamic Distributed Applications," Institut für Informatik, Technische Universität München, Germany.

## 2. System Model

The algorithm operates under an asynchronous distributed system model defined by processes, events, and messages:

- **Process Model:** A distributed computation consists of a dynamic set of processes $P$. Processes do not share memory and act independently.

- **Event Model:** Each process $p_i$ executes a sequence of events $E_i = \{e_i^1, e_i^2, \dots\}$. These events are atomic and totally ordered locally by the program order ($\rightarrow$). Events are internal state changes, send or receive events.

- **Message Model:** Processes communicate exclusively by sending and receiving messages over a network. Messages are assumed to be delivered reliably and with a finite delay, but they are not strictly guaranteed to arrive in FIFO order unless explicitly enforced by the underlying channel.

  When a send event $e_i^x$ is received by process $p_j$, a receive event $e_j^y$ is created, introducing a synchronization dependency between the two process. This extends the local sequence into a global partial order known as the "happened before" relation.

### The "Happened Before" Relation ($\Rightarrow$)

To trace causal dependencies across local execution sequences, Lamport defined the "happened before" relation ($\Rightarrow$) as the smallest strict partial order on the global set of events $E$:

- Local Precedence: If $e_i^x \rightarrow e_i^y$ within the same process $p_i$, then $e_i^x \Rightarrow e_i^y$.
- Message Causality: If $e_i^x$ is the sending of a message and $e_j^y$ is the receipt of that same message by process $p_j$, then $e_i^x \Rightarrow e_j^y$.
- Transitivity: If $e_i^x \Rightarrow e_j^y$ and $e_j^y \Rightarrow e_k^z$, then $e_i^x \Rightarrow e_k^z$.

If two events $e_i^x$ and $e_j^y$ have no causal dependency in either direction ($\neg(e_i^x \Rightarrow e_j^y) \land \neg(e_j^y \Rightarrow e_i^x)$), they are defined as concurrent ($e_i^x \parallel e_j^y$) and may execute in parallel.

### Logical Clocks

Logical clocks map events to logical timestamp values $C$ to quantify causality without physical time. Any correct logical clock must satisfy

$e_i^x \Rightarrow e_j^y \implies C(e_i^x) < C(e_j^y)$.

There are various ways to create a logical clocks. Here we describe the Distributed Vector Clock.

## 3. Data Structure

Each peer $p_i$ maintains its local clock $C_i$ as an **associative map (or dictionary)**.

- The map associates a specific peer ID to a scalar clock value: $C_i(e_i^x) = \{peer\_id \mapsto scalar\_value\}$.
- $C_i(e_i^x)[k]$ represents the latest scalar clock value that process $p_i$ knows from process $p_k$ at the time of event $e_i^x$.
- The size of this map is bounded only by the number of unique peers from which $p_i$ has directly or indirectly received clock updates.

## 4. Initialization

When a peer $p_i$ is created or initiates its first event $e_i^0$, its local clock map is initialized with a single entry representing its own local time:

$$C_i(e_i^0) = \{i \mapsto 0\}$$

## 5. Update Rules

The local clock map $C_i$ is updated dynamically whenever a peer executes an event.

### 5.1 Message Reception (Dynamic Map Expansion)

When a peer $p_i$ executes a receive event $e_i^x$ for a message $m$ sent by peer $p_j$ at event $e_j^y$, $p_i$ combines the incoming clock map $C_j(e_j^y)$ with its own map $C_i(e_i^{x-1})$, resulting in $C_i(e_i^{x})$:

For every peer ID $k$ present in the keys of $C_j(e_j^y)$:

- **Dynamic Expansion (New Peer):** If the peer ID $k$ does not exist in $C_i(e_i^{x-1})$, a new key-value pair is added to the receiver's map:

$$C_i(e_i^x)[k] = C_j(e_j^y)[k]$$

- **Updating Existing Peer:** If the peer ID $k$ already exists in $C_i(e_i^{x-1})$, the local value is updated to the maximum of the two recorded scalar values:

$$C_i(e_i^x)[k] = \max(C_i(e_i^{x-1})[k], C_j(e_j^y)[k])$$

### 5.3 Message Sending

Send messages do not result in a change of the clock. Thus for a send event $e_i^x$:

$$C_i(e_i^x) = C_i(e_i^{x-1})$$

### 5.2 Local Event Execution

For any event $e_i^x$ occurring on peer $p_i$ (including send events, receive events, and internal state changes), the peer increments its own scalar clock value in the map:

$$C_i(e_i^x)[i] = C_i(e_i^{x-1})[i] + 1$$

## 6. Dependency and Concurrency Checking

### 6.1 The "Happened Before" Relation ($<$)

The $<$ relation between two clocks $C_i(e_i^x) < C_j(e_j^y)$ evaluates to true if and only if both of the following conditions are met:

1. The two clock maps are not identical: $C_i(e_i^x) \neq C_j(e_j^y)$
2. For every peer ID $k$ present in the keys of $C_i(e_i^x)$, that same peer ID $k$ exists in $C_j(e_j^y)$, and the associated scalar value in $C_i$ is less than or equal to the scalar value in $C_j$:

$$C_i(e_i^x)[k] \le C_j(e_j^y)[k]$$

### 6.2 Causal Dependency Test ($\Rightarrow$)

A simplified, non-symmetric test determines if event $e_i^x$ causally precedes event $e_j^y$ ($e_i^x \Rightarrow e_j^y$). Because the map tracks the originating peer's ID natively, the check reduces to comparing the scalar values for the sender's ID:

$$e_i^x \Rightarrow e_j^y \iff C_i(e_i^x)[i] \le C_j(e_j^y)[i]$$

_(Note: This requires that peer ID $i$ is present in $C_j(e_j^y)$.)_

### 6.3 Concurrency Test ($\vert{}\vert{}$)

Two events are concurrent ($e_i^x \vert{}\vert{} e_j^y$) if neither event causally affects the other. This symmetric test is defined as:

$$e_i^x \vert{}\vert{} e_j^y \iff \neg(C_i(e_i^x) \le C_j(e_j^y)) \land \neg(C_j(e_j^y) \le C_i(e_i^x))$$

Because the associative maps lack fixed structural indices, evaluating general concurrency requires iterating through the keys of both maps, resulting in a complexity bounded by $O(\vert{}C_i(e_i^x)\vert{} \times \vert{}C_j(e_j^y)\vert{})$.
