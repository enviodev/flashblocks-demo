# HyperIndex + Flashblocks

This demo shows how to use Flashblocks with HyperIndex.

With HyperIndex v3, users can use HyperSync and RPC together to get the benefits of both. HyperSync is used for fast historical syncing, and RPC is used for live indexing at the chain head. This avoids the small delay you usually get when indexing live data only with HyperSync.

The current head lag with HyperSync is only a few milliseconds on all chains.

## Run the Indexer

First, install the dependencies:
```bash
pnpm install

```
Make sure you have the required tools installed, as listed in the [prerequisites](https://docs.envio.dev/docs/HyperIndex/getting-started#prerequisites).


To run the indexer locally, run:
```bash
pnpm dev
```

## How It Works

HyperIndex keeps track of the latest block. When it reaches that block, the isReady flag becomes true. After that, HyperIndex switches from HyperSync to RPC for live data.