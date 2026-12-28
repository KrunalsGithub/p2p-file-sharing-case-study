# Peer-to-Peer File Sharing

A team project in C exploring peer discovery and direct file transfer.

## Design

A UDP index server tracks shared content and the peers that hold it. Peers use the index for discovery, while file transfers go directly between peers over TCP. This separates content lookup from the transfer itself.

## Testing

The team tested the application locally and on Fedora lab virtual machines with multiple peers, then compared transferred files with their originals.

## Team and scope

I worked on this project with Zimraan Haider, Salman Haque and Basil Ibrahim. This case study is based on our team report, which does not break down implementation by individual.

This repository contains a project summary only; the source code is not included.
