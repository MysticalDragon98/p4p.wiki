# The P4P Protocol

P4P is a sophisticated protocol implementation built using Node.js, designed to facilitate the development and operation of decentralized, multi-protocol networks. By leveraging the P4P protocol, you can create networks where nodes collaborate to exchange value, data, and functionality across multiple technological environments. The P4P protocol aims to remove the barriers between different communication protocols and decentralized platforms, creating an interoperable layer where different systems can seamlessly interact.

At its core, the P4P protocol is a decentralized, peer-to-peer (P2P) network architecture that supports a wide range of applications—from decentralized storage to blockchain integration, smart contract execution, and beyond. This flexibility makes P4P not just another networking solution, but a modular and extensible platform for decentralized systems innovation.

## Networks

A network in the context of P4P represents a collection of interconnected P4P nodes that adhere to a shared set of configurations. These configurations define the behavior of the nodes, and the specific conditions under which they can exchange data and value with other nodes.

A network represents a collection of interconnected p4p nodes, sharing specific configuration settings. A node can decide whether to create or to connect to an existing network.  Ultimately, a network is just a set of rules that define how the nodes inside should behave, and with which other nodes they are able to connect.

At its core, a P4P network is defined by its ruleset. These rules dictate how the nodes behave, how they interact with one another, and which nodes are authorized to communicate within the network. These rules can also be designed to determine the level of trust between nodes—whether the network operates in a permissionless, open environment where any node can join, or in a permissioned environment where only selected nodes can participate, enhancing security and control.

### Network Settings

Every P4P network is uniquely identified by a networkId, which serves as the primary identifier for the network within the P4P ecosystem. This networkId ensures that each network can be distinguished from others, even if they share similar configurations or purposes.

In addition to the networkId, each network contains a NetworkSettings object that defines the specific rules and configurations the nodes must follow. This object ensures that the behavior of the nodes within the network remains consistent and adheres to the intended parameters. The NetworkSettings schema follows the structure below:

```ts
type NetworkSetting = {
  name: string; // Custom Name for the network
  salt: string; // Custom Salt to differentiate it from other networks
  netmask: string[]; // Rules of which range of ips can connect to this network
}
```

| field |                                 description                                      | required |
|-------|----------------------------------------------------------------------------------|----------|
| **name**  | Human-readable identifier for the network, chosen by the creator of the network. |    Yes   |
| **salt** | The salt is a unique value used to further differentiate this network from others, even when they share similar settings. | Yes |
| **netmask** | The netmask is an array of IP ranges expressed as strings. These define which IP addresses are allowed to connect to the network. | Yes |

### Network ID
In the P4P protocol, the networkId is represented as a **Decentralized Identifier (DID)**, specifically formatted as Network(cid). This structure makes the networkId not only a unique identifier but also a pointer to crucial network metadata stored in a decentralized manner via IPFS.

The CID is an immutable, cryptographic hash that references the content (in this case, the network settings) stored on the IPFS network. This ensures that the settings are tamper-proof, verifiable, and universally accessible by nodes within the P4P network. Since IPFS is a decentralized storage system, storing the network settings as an IPFS CID guarantees that no single party controls the data, preserving the decentralized nature of the P4P protocol.

### Connecting to an existing network

Connecting to an existing network involves several steps to ensure that the node adheres to the network’s specific configuration and security rules. To connect to an existing P4P network, the node first needs the networkId.

Once the networkId is acquired, the node retrieves the network settings stored in IPFS using the CID from the `networkId`.
Then you are able to communicate with nodes within the network as long as you follow the rules defined in the NetworkSettings.


### Setting up a network

In the P4P protocol, creating a network is the first step towards establishing a decentralized, peer-to-peer environment where nodes can securely exchange data, resources, and value. When a node creates a network, it becomes responsible for defining the network’s fundamental rules and configurations, which all participating nodes will follow.

```ts
{
  name: "Private Research Network",
  salt: "unique-research-123",
  netmask: ["192.168.10.0/24"]
}
```

**1. Define Network Settings**

The first step in creating a P4P network is defining the NetworkSettings.

**2. Upload Network Settings to IPFS**

Once the NetworkSettings are defined, the next step is to store them on the InterPlanetary File System (IPFS). This process involves uploading the settings file to IPFS, which generates a unique Content Identifier (CID). The CID is a cryptographic hash that points to the specific file containing the network’s configuration.

The result is a CID that looks something like this:
```
bafybeibcbrjhr24hgdvx7ui6n57bq2bsadid24nhsd5rktk72wdzxi5ota
```

**3. Create the networkId (DID)**

After uploading the network settings to IPFS, the network is assigned a unique identifier known as the networkId. This is structured as a Decentralized Identifier (DID) and takes the form: `Network(cid)`

Where the cid is the IPFS Content Identifier generated in the previous step. For example, if the CID of your network settings is `bafybeibcbrjhr24hgdvx7ui6n57bq2bsadid24nhsd5rktk72wdzxi5ota`, the networkId will be:

```
Network(bafybeibcbrjhr24hgdvx7ui6n57bq2bsadid24nhsd5rktk72wdzxi5ota)
```

**4. Share the network**

Once the network has been created and the networkId is established, the next step is to broadcast this information to potential participants. Other nodes then will be able to connect to your network via the `networkId`.