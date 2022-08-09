* Review club
	- Good opp, lots of new contributors
	- Best time for the meeting tbd 
	- Jitsi vs slack vs…? Tbd 

* First LDK blog post: https://docs.google.com/document/d/1jkOtc-fxJqyJ6V04IikOlJLtM4lAb6CjM3WWzsKVxDM/edit comments welcome (due by thursday!) 
	- Question of style/tone here, comments welcome there too 

* Jeff to create a google calendar event for this meeting


## Releases
* 0.0.107 out! Thanks everyone 
* 0.0.108 (https://github.com/lightningdevkit/rust-lightning/milestone/26) 
	- Released 
* 0.0.109 (https://github.com/lightningdevkit/rust-lightning/milestone/25)
	- Async KV Store Persister #1470
	- Two prios: redoing monitor tempfail api, and taking advantage of that with kvstorepersister trait that’s asynchronous 
	- Fixes sensei issues
	- 2nd prio is fixing get_claimable_balance to work w revoked outputs from the counterparty, needs review 
	- In general we want to have a quicker release cadence 

## Roadmap Progress
* Developer support
	- Arik + jeff presented at btc++ conf in austin on LDK. vid coming soon 
	- Gave a good overview of ldk, useful to get feedback from people too 
	- A couple people there used sensei for the hackathon
	- The fact that we had fewer actual projects use ldk direction - there were 4 diff sponsors to the hackathon that were sponsoring prize money if you used their project. One was sensei tho, so that’s good. 


* Payment protocols
	- Val’s update.. Can’t write and talk sorry
	- Offline receive
		- Big win for mobile usage 
		- Depends on OMs (onion msgs) 
		- Depends on PTLCs (therefore depends on taproot) 
		- Later this year, someone will need to sign up for this 
* Language bindings
	- No specific update, matt’s been traveling 
* Taproot support
	- Laolu sent out an update, linked in ln summit link below
* Anchor outputs
	- No update, wpaulino has been working on other smaller issues. But should be starting … <jitsi dropped him>
* Lightning Service Provider (LSP)
	- John carvalho: there’s biweekly lsp meetings, private for now. Mostly roy and our cto working on an initial basic spec. Once that’s going, we’ll evolve it and have discussions about what extra functionality needs to be added there, marketplaces, multiple lsps, but for now just trying to get it off the ground 

## Dependent Projects
* validating-lightning-signer (https://gitlab.com/lightning-signer/validating-lightning-signer)
	- Devrandom: working on allowing the signer to be intermittently connected. Currently no way to do that, we just panic/kills the process. Intermittently available signers are an important use case for VLS and in general for sensei too, all of the signers are going to be intermittent 
	- Ken sedgwick: working with SoB mentee on demo, myself working on how to run trial mainnet runs using CLBoss as an example use pattern 
* BDK-LDK / Sensei (https://github.com/johncantrell97/bdk-ldk)
	- Jcantrell: bdk-ldk thing, i think it was elias who was talking abot using that as a base, upstreaming it into some kinda ldk-based lib for a simplified api with electrum. Not being worked on by me, so either removing it from this list or migrating it to whatever inside of ldk uses it. 
	- For sensei, not much. Successfully updated to ldk 108 and bdk 19. 
	- Talking to joost at bottlepay, he’s setting up a pathfinding benchmarking project. Reached out cuz he wasn’t sure the best way, wanted grpc apis. I told him he could use sensei, tho wasn’t sure it’s the most honest representation of ldk pathfinding. He’s open & wants the process to be fair, may want to ask you guys how to expose ldk pathfinding so it’s a fair comparison. Not sure best way to talk to him 
* PeerSwap (https://lightningdevkit.slack.com/archives/C025NPCA12M/p1648660926849929?thread_ts=1648435185.871349&cid=C025NPCA12M)



## LN Summit (https://lists.linuxfoundation.org/pipermail/lightning-dev/2022-June/003600.html)
* Simple Taproot Channels
* Lightning Gossip
	- Decided to go with gossip 1.5 instead of gossip 2.0 
* Onion Messages & DoS
* Blinded Paths, QR Codes & Invoices
* LN-URL + BOLT 12

## Misc
* review begs?

