Chair: @ariard

### Participants

arik-so
TheBlueMatt
ariard
devrandom
valentinewallace
jkczyz
moneyball
sr-gi
LLFourn

### Ongoing Work

Signer "phase 2" API (#723/#742)
LDK java bindings
LDK wasm bindings
Offchain-to-onchain preimage claiming (#611)

## Discussions 

Dropping #575, a spec update would be better instead of a non-announced channel policy variable.

Ongoing spec discussions around channel jamming. Big spec update has been quite stale due to a lack of coordination on hard-topics between devs teams. Hopefully adopting a better process by archiving discussions in one place ([lightning-docs](https://github.com/t-bast/lightning-docs/)).

The Sample Node : a piecemeal part of the dev onboarding process is a showcase simple node, ready-to-be-forked by application developers to learn about library architecture. It should be easy to maintain it and serve also a testing tool for RL devs. Needs to take (#614) as dependency.

To support LN packets experimentation (PTLC/DLC), RL internal transactions handling should be refactored. Hopefully, as these refactoring are needed long-term for Schnorr support they should be kept in-tree.

As a general point, opening PRs first as a draft is recommended.

### Top-of-Stack Reviews

611
742 -> 723
646
736
