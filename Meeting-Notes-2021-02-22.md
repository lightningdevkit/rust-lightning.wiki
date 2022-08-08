Chair: @arikso

### Attendees

- ariard
- bmancini55
- jkczyz
- sr-gi
- Pavlenex
- valentinewallace
- TheBlueMatt

### rust-lightning

- On track to release [0.0.13](https://github.com/rust-bitcoin/rust-lightning/milestone/12)
  - Outstanding PRs: [646](https://github.com/rust-bitcoin/rust-lightning/pull/646) (MPP), [756](https://github.com/rust-bitcoin/rust-lightning/pull/756), [791](https://github.com/rust-bitcoin/rust-lightning/pull/791), [803](https://github.com/rust-bitcoin/rust-lightning/pull/803)
  - Potentially included PRs: [802](https://github.com/rust-bitcoin/rust-lightning/pull/802)
- Other open PRs: [794](https://github.com/rust-bitcoin/rust-lightning/pull/794)

### LDK

- Bindings
  - Feature exposure for C bindings close to completion
    - To be incorporated into "regular" Java and Android libraries
  - Targeting this week for decent-ish Swift generator
  - Nearing completion of [`NetGraphMsgHandler`](https://docs.rs/lightning/0.0.12/lightning/routing/network_graph/struct.NetGraphMsgHandler.html) for Python bindings
- Documentation
  - Updated Use Cases page
- Sample implementations
  - Landed ChannelManageer persistence ([752](https://github.com/rust-bitcoin/rust-lightning/pull/752))
  - SPV client pending review ([791](https://github.com/rust-bitcoin/rust-lightning/pull/791), see above)

### Dogfooding

Discussion of testnet vs signet, tendency towards testnet due to client diversity

### Protocol

- Channel jamming mitigation proposal
  - Not super secure yet, per Antoine's review
  - Low priority, tabled until shorter term goals are accomplished
- Warning messages
  - Create task for implementing warning messages per proposal, replacing IgnoreError
  - Compare warn/ignore list with Rusty as added protocol compatibility/drift check

