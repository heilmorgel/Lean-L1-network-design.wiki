# Introduction

## What do you find here?
Most networks grow over time without a good concept for growth. Often there are made some compromises because installing new cables from the serverroom is too expensive. Or sometimes temporary solutions become fixed standard because nobody replaces them by a solid solution.

This document suggests an advanced network concept which is already suitable for smaller networks, but is easily expandable to bigger networks and perfectly scalable. The idea for this concept was born by restructuring a company network with approx 2500 endpoints and 25 distribution racks. We realized it in 2022 and it's running great since then.

## Goals
* The network should offer full redundancy. No single points of failure allowed.
* Keep the costs as cheap as possible. No one likes spending money for nothing.
* Scalability. Today you may have 10 distribution racks, tomorrow 100 or more.
* Scalability. Even if 10 Gbit/s seem fast today, you'll probably need more tomorrow.
* Easy troubleshooting. Don't lose time with different connection technologies or flapping spanning trees.
* Follow the standards for structured cabling.

## Preliminary decisions

* We'll use singlemode cables for backbone cabling. No multimode, copper or other media. Singlemode is not that expensive anymore, but offers a lot of advantages.
    * Speed: There are plenty of transceivers even for highest speeds. Currently the transceiver is limiting the speed, physics on the cable would allow way more.
    * Range: While other media has range limitations (copper 100m, multimode fiber 330m if running on 10G), singlemode fiber offers long range reliable connections. 10 km and more aren't really a problem.
    * Scalability: there are [WDM](https://en.wikipedia.org/wiki/Wavelength-division_multiplexing) technologies available for singlemode which offers additional scalability.
* No [STP](https://en.wikipedia.org/wiki/Spanning_Tree_Protocol) based redundancy. STP needs some time to restructure the network if an active connections has an outage. 

# Theory - Layer 1 design
# Theory - Layer 2 design

Hands on!
# Core rack design
# Distribution rack design



