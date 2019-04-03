# Console commands and Rpc Api

## abandontransaction "txid"
Works on transactions not in the blockchain or mempool, used in testing.

<pre><code>abandontransaction "0cc99a30bc2064041ea4263835b4ed594ff500c56d6b14e4970aeee548e71389"

Transaction not eligible for abandonment (code -5)</code></pre>


## abortrescan
Stops a wallet rescan triggered by a command such as importprivkey. This command can be issued by opening a 2nd command line window (where the first window is scanning), in which case the command will stop the scan and return "true".

<pre><code>merci-cli abortrescan

true</code></pre>

## addmultisigaddress nrequired ["key",...] ( "account" "address_type" )
Add a multisignature address to the wallet so you can receive and send from that address. Run the command on each machine that will be signing and backup the wallet.dat file. The address can be a Merci address or hex-encoded public key. Use importaddress to add the multisig address on each signing wallet.

This functionality is only intended for use with non-watchonly addresses. See importaddress for watchonly p2sh address support. Use of account is DEPRECATED). See also validateaddress.

<pre><code>addmultisigaddress 2 "[\"MD9bddderppKowaarevnk23N223jm\",\"MJrbwkWK1nrkdWvkV3mD57Kqd8\"]"

{
  "address": "mHB9w64hHbm2YtCxyqS8kG3g77b2gbSvK",
  "redeemScript": "5321538ef45ab52bd53508adfda3cfe82ebcaf0495963729e5ff2a8e5aeecdd4cdd23daea03cf4394ad4c578caff2d297ce937c3afba5bc56f31c786b2addf56c72ab"
}</code></pre>

## addnode "node" "add|remove|onetry"
Attempts to add a node with a known IP address. This command is useful for new wallets that are having trouble making peer connections. Here are some good IP addresses to add, you can put these commands in one after another, then the wallet will try for a few minutes to make a peer connection with each. mercid returns nothing:

<pre><code>addnode [node ip address:port] add

null
</code></pre>

## backupwallet "destination"
The destination can be a filename or path with a filename. The wallet must be fully decrypted (not just for staking only) for this command to work. merci-qt will returns "null", mercid returns nothing. On Windows:

<pre><code>backupwallet "C:\Users\<username>\Desktop\Backups\backup2018-10-21.dat"

null</code></pre>

## bumpfee "txid" ( options )
Bumps the fee of a transaction, replacing it with a new transaction by adjusting the change. The new fee can be calculated automatically or by using various options.

## callcontract "address" "data" ( address )
<pre><code>
Arguments:

"address" (string, required) The account address
"data" (string, required) The data hex string
address (string, optional) The sender address hex string
gasLimit (string, optional) The gas limit for executing the contract
TO COME</code></pre>

## clearbanned
Clear all banned nodes IPs. merci-qt returns "null", mercid gives no response.

<pre><code>clearbanned

null
</code></pre>


## createcontract "bytecode" (gaslimit gasprice "senderaddress" broadcast)
Publish a smart contract for the given bytecode, using default gas price of 0.00000040 and gas amount of 2,500,000. Returns the transaction ID and the contract address hash.

<pre><code>
createcontract [bytecode]

{
  "txid": "a1d823cb5ce776200dcbe729d901d4e1d31ad5bb8d835db0f704g73ac8e74d3",
  "sender": "QfdR8vwd69oMi2xeeSe8XBgv3mku27ukh",
  "hash160": "efe574bu5ce54a7eb33f96e4336accbed826ffe",
  "address": "4853cd349027fe239fed85837456b3c48aae42a"
}
</code></pre>


## createrawtransaction [{"txid":"id","vout":n},...] {"address":amount,"data":"hex",...} ( locktime ) ( replaceable )
Create a hex-encoded raw transaction sending some inputs to outputs. The transaction must then be signed and sent to the network, see signrawtransaction and sendrawtransaction. Returns a hex-encoded raw transaction. If you are sending coins make sure to create a change address so the change can be returned; any difference between the input values and output values will be taken as the transaction fee. If you don't work out the math you could pay a big transaction fee.

<pre><code>
createrawtransaction "[{\"txid\":\"17b3f9ef530695ef2e0368e445a3b59bf12811bdfd42325bb14248e72deb7e2\",\"vout\":0}]" "{\"Qd5eHho389mJMCxSzAbe31w2vntTc7192\":1.0, \"QdXtq55Bf443Lkme2hdj4mD8KKepk32f6\":0.99}"

020000001d637cf207c6418fb6220cfcb2b141ba5d230f0ba0a43c68b358aff9a8a6000000000fffffff0509e5f50480000001983a952d5fb15a70832ffdc3cadd3dc7749a49bf053ed6defacd09ef6060000000187aa814bd4ae4167bebbf56bb7c51c5eabf35d50a5c6e7f33ad0000000
</code></pre>

## decoderawtransaction "hexstring" ( iswitness )
Gives the decoded data from a raw hex-encoded transaction. Here we decode the results from createrawtransaction above.

<pre><code>
decoderawtransaction [hexstring]

{
  "txid": "c93dace459f5ac38c9d28ded224e47364abdde5e3fa947dc2d9c4422afb8852",
  "hash": "c93dace459f5ac38c9d28ded224e47364abdde5e3fa947dc2d9c4422afb8852",
  "version": 2,
  "size": 119,
  "vsize": 119,
  "locktime": 0,
  "vin": [
    {
      "txid": "17b3f9ef530695ef2e0368e445a3b59bf12811bdfd42325bb14248e72deb7e2",
      "vout": 0,
      "scriptSig": {
        "asm": "",
        "hex": ""
      },
      "sequence": 4384362583
    }
  ],
  "vout": [
    {
      "value": 1.00000000,

    }
  ]
}
</code></pre>

## decodescript "hexstring"
Decode a hex-encoded script, for example, decode the script for a mulitsig address:

<pre><code>
decodescript 52460396bc49812bad50949fbc0bbd44e95bf32a5695519b3ff267a5d93cba3bd169b2393cd4864da4c2786dd3322fcfcb239c3db185ef33fa14836b8fecf36c68bb84ddac92f2

{
  "asm": "2 0396c2483bbc207827fbc06fb32f48bf28450b5fb973032b742aeedd98dadcf3ba 02ba529ef3455bcc4339dbd7269acc2de135ff65a33c706a9beef48c37ab2a95ab 2 OP_CHECKMULTISIG",
  "reqSigs": 2,
  "type": "multisig",
  "addresses": [
    "Qgw5Ds4Py6J2oBX3EKP3kyde2UpnWn7eV",
    "QK3bx79fzkei5XF7h2q7wB4s6MK99u29x"
  ],
  "p2sh": "mKa7c52cX97eK4vdk35jV442p3j59hk3R"
}
</code></pre>

## disconnectnode "[address]" [nodeid]
Disconnects a peer (node) using either the IP address or node number. Qtum-qt will return "null", qtumd will return nothing.
<pre><code>
disconnectnode [node ip:port]

null
</code></pre>

## dumpprivkey "address"
Displays the private key for a given address in WIF (Wallet Import Format). The wallet must be unlocked (and not for "staking only") for this command to work.

<pre><code>
dumpprivkey "MEtevder1DaT21Z6L3Pw52UexuP8zW4mY6h"

L3vaEHms4VpciP85UsufQf3Gfa9p5gatBGm6Z4rD8FxzFLdXE5V
</code></pre>

## dumpwallet "filename"
Writes all the wallet private keys to a file in clear text (unencrypted) format. The wallet must be fully decrypted (not just for staking only) for this command to work. Returns the filename. Dumpwallet will save all the private keys and their addresses; it will not save watchonly addresses (which do not have private keys in the wallet). This file contains all the private keys in the wallet (1,000 or more), be very careful and do not store the dump file online.

<pre><code>
On PC:

dumpwallet "C:\Users\<username>\Desktop\Backups\dump 2018-10-30.txt"

{
  "filename": "C:\\Users\\<username>\\Desktop\\Backups\\dump 2018-10-30.txt"
}
File:

  Wallet dump created by Merci v0.16.1.0-0806c12c4-dirty
  * Created on 2018-10-31T01:56:32Z
  * Best block at time of backup was 241161 (b11d5169d66d39cbcd848e2ea3f9adfcee1c22af945f100aec9e762d88609e2e),
    mined on 2018-10-31T01:55:28Z

  extended private masterkey: 
On Mac:

dumpwallet /Users/<USERNAME>/Desktop/dump_2018-12-15.txt

{

  "filename": "/Users/<USERNAME>/Desktop/dump_2018-12-15.txt"

}
File:

  Wallet dump created by Merci v0.16.1.0-47a30461d-dirty
  * Created on 2018-12-16T02:22:59Z
  * Best block at time of backup was 148510 
(ca8a9457a69882b395bf56671e3661e148d3aca4a7b6c77398804229e7fb58f4),
    mined on 2018-05-06T02:45:52Z

  extended private masterkey: 

</code></pre>

## encryptwallet "passphrase"
Encrypts the wallet with "passphrase" for first-time encryption. After encryption, any calls that interact with private keys such as sending or signing will require passphrase entry to enable these functions. See also walletpassphrase, walletlock and walletpassphrasechange. After this command runs, the wallet will shut down.

<pre><code>
encryptwallet "you should always use a long and strong passphrase"
(wallet exits)
</code></pre>

## estimatefee nblocks
Will be DEPRECATED.

## estimatesmartfee conf_target ("estimate_mode")
Estimates the approximate fee per kilobyte needed for a transaction to begin confirmation within conf_target blocks.

## fromhexaddress "hexaddress"
Converts a raw hex address to a base 58 pubkeyhash address. Returns the base58 pubkeyhash address.

<pre><code>
fromhexaddress 9467c4cbd6c4bb736cf4724de25a298bc529bfa3

MXvNrewL3D2NkdPgt20rYrGkSPCggwkKbqa

See gethexaddress to convert a base58 pubkeyhash to a hex address.
</code></pre>

## getaccountaddress "account"
Returns the current Merci address for an account. Use the null account "" for the default address.

<pre><code>
getaccountaddress "My trading Acct 101"

MertvGW47jcS38NGz9cV6WtK2d3JqhQv5
</code></pre>

## getaccountinfo "contract address hash"
Returns information about a contract including storage (the MRC20 balance for every address) and the code. The command may take several minutes to return, depending on the size of the storage (number of token holders). 

## getaddednodeinfo ( "node" )
Returns information about nodes that have been manually added using the addnode command.

<pre><code>
getaddednodeinfo
[
  {
    "addednode": "[node ip:port]",
    "connected": true,
    "addresses": [
      {
        "address": "[node ip:port]",
        "connected": "outbound"
      }
    ]
  },
  {
    "addednode": "[node ip:port]",
    "connected": true,
    "addresses": [
      {
        "address": "[node ip:port]",
        "connected": "outbound"
      }
    ]
  }
]
</code></pre>

## getaddressesbyaccount "account"
Returns the list of addresses for the given account.

<pre><code>
getaddressesbyaccount "MyAccount1"

[
  "Mz23fZ3dx13suFL53hjRyLSmfpYc87CQ6m",
  "M12fegg46MkSW7N6gzJcv3Wt8Sd32qaPce"
]
</code></pre>

## getbalance ( "account" minconf include_watchonly )
Get the balance in MERCI for a wallet.

<pre><code>
getbalance

1.53160855
</code></pre>

## getbestblockhash
Returns the block hash of the most recent block.

<pre><code>
getbestblockhash

a18adc4fb204fe1818c30e3003fa8c8bf1833692d6df7dbb66d1569d27b18f8e
</code></pre>

## getblock "blockhash" ( verbosity )
Returns information about a block.

<pre><code>
getblock a18adc4fb204fe1818c30e3003fa8c8bf1833692d6df7dbb66d1569d27b18f8e

{
  "hash": "a18adc4fb204fe1818c30e3003fa8c8bf1833692d6df7dbb66d1569d27b18f8e",
  "confirmations": 1,
  "strippedsize": 1642,
  "size": 1678,
  "weight": 6604,
  "height": 244847,
  "version": 536870912,
  "versionHex": "20000000",
  "merkleroot": "8b5bc1b8201c483b3d2a8ea528429c73755cd4d026f4ea9ec000a8b9ff4d6913",
  "hashStateRoot": "8c72ed6a22f205a31965acc8deb4e5a83aa1b3e9c2eb72b41fb966c244bbf7ae",
  "hashUTXORoot": "a4a9138f1c02a7a8f2948cf255be5c85a774f0c58e55e754eeed83e41e44b0e3",
  "tx": [
    "be6f9a76ea5e495102504bcd4e0975006f9287421535eb830812bf225fd85a81",
    "ef1153d23cbf664ddf37e93ad3995c77faba5f9425c9a8edf07173d10d68cc7d",
    "28368d7c9afe354ee47322a21943191f41adef227b4cd28f808672a5fd6502ca",
    "287ba39ef4b2f08dcf94bca8390749440fa3ef955c7270dc13ceff63d5a547a0",
    "d9454d185072e44b7eedfd7d99d547af715e7966b774cc58c4378cd21404b6c1"
  ],
  "time": 1539478304,
  "mediantime": 1539478016,
  "nonce": 0,
  "bits": "1a06ff51",
  "difficulty": 2397623.192092059,
  "chainwork": "0000000000000000000000000000000000000000000000ae38c2396a362a5cad",
  "previousblockhash": "4844ea8b549bda9a1d95050d68846f5943f07fbb39709cdd0c386efea193582d",
  "flags": "proof-of-stake",
  "proofhash": "00018df67d4d91255e3ccc6256ec894267aedddb0b17addc27984d33bbda0163",
  "modifier": "a7d1d4fd5670a282ae5c8f231d3473eaa21ae89fe344f8101847fc11da8e6262",
  "signature": "3044022019ef654d26e49f7bfa8cd2793fb4db7ab9017f82ec480f723230633a68757fb0022006d9137a72b61faf249587dcc323c1b097bfd1c923fba6be543d4d5227d4fc15"
}
</code></pre>

## getblockchaininfo
Returns information about the blockchain. Here "blocks" equals "headers", so this wallet is synced to the latest blocks. "moneysupply" gives the total MERCI created (genesis blocks + all block rewards). "size_on_disk" gives the local storage size for blocks.

<pre><code>
getblockchaininfo

{
  "chain": "main",
  "blocks": 299495,
  "headers": 299495,
  "bestblockhash": "5a414f062b69ed29b50decd5b06a810b6c9d7970e1596386447f89798fa3ca7e",
  "difficulty": 3024079.571373563,
  "moneysupply": 101177980,
  "mediantime": 1547361808,
  "verificationprogress": 0.9999963369857782,
  "initialblockdownload": false,
  "chainwork": "0000000000000000000000000000000000000000000000d32917f4beda97dea",
  "size_on_disk": 1533747593,
  "pruned": false,
  "softforks": [
    {
      "id": "bip34",
      "version": 2,
      "reject": {
        "status": true
      }
    },
    {
      "id": "bip66",
      "version": 3,
      "reject": {
        "status": true
      }
    },
    {
      "id": "bip65",
      "version": 4,
      "reject": {
        "status": true
      }
    }
  ],
  "bip9_softforks": {
    "csv": {
      "status": "active",
      "startTime": 0,
      "timeout": 999999999999,
      "since": 6048
    },
    "segwit": {
      "status": "active",
      "startTime": 0,
      "timeout": 999999999999,
      "since": 6048
    }
  },
  "warnings": ""
}
</code></pre>

## getblockcount
Returns the number of blocks in the main (longest with most difficulty) blockchain.
<pre><code>
getblockcount

844848
</code></pre>

## getblockhash height
Returns the hash of the main blockchain for the given block height (not an orphan block).

<pre><code>
getblockhash 844848

8c0a43d58e96bd081209243eb9406c98ab3771c900cc05d793a62c48f3b1c03f
</code></pre>

## getblockheader "hash" ( verbose )
Returns hex or decoded data for the header of the given block hash.

<pre><code>
getblockheader 8c0a43d58e96bd081209243eb9406c98ab3771c900cc05d793a62c48f3b1c03f

{
  "hash": "8c0a43d58e96bd081209243eb9406c98ab3771c900cc05d793a62c48f3b1c03f",
  "confirmations": 1,
  "height": 244848,
  "version": 536870912,
  "versionHex": "20000000",
  "merkleroot": "55e9df47918882e9da67fca364102785f95f630277251e0f02c5a999a5ad7222",
  "time": 1539478576,
  "mediantime": 1539478048,
  "nonce": 0,
  "bits": "1a057777",
  "difficulty": 3068960.095125648,
  "chainwork": "0000000000000000000000000000000000000000000000ae38f10db922d370e0",
  "hashStateRoot": "8c72ed6a22f205a31965acc8deb4e5a83aa1b3e9c2eb72b41fb966c244bbf7ae",
  "hashUTXORoot": "a4a9138f1c02a7a8f2948cf255be5c85a774f0c58e55e754eeed83e41e44b0e3",
  "previousblockhash": "a18adc4fb204fe1818c30e3003fa8c8bf1833692d6df7dbb66d1569d27b18f8e",
  "flags": "proof-of-stake",
  "proofhash": "00001121392ae309cf450c96f461cc4dcbaab48a07da28b3c391774a5051ea13",
  "modifier": "d48db9884b7fd19852db420ad8faee6a51ca122574c041155965ac7de4cfe10c"
}
</code></pre>

## getchaintips
Return information about all known tips in the block tree, including the main chain as well as orphaned branches. Will display chain tips since the wallet launched because only the main chain will be synced from other peers when this wallet launched. The status "active" is the mainchain, "valid-fork" are orphan blocks, and "valid headers" are not on the blockchain.

<pre><code>
getchaintips

[
  {
    "height": 244849,
    "hash": "87458fe59d6f0e7957030d1a30029dad1ef94782d747db46e5e83effa45caa4c",
    "branchlen": 0,
    "status": "active"
  },
  {
    "height": 244315,
    "hash": "7689474e181547e41c4ffc0afbbcb037b2a680bca52f93d186fe58a849cecc0f",
    "branchlen": 1,
    "status": "valid-fork"
  },
  {
    "height": 242324,
    "hash": "7da31893bf1e531b67711d7e831dd799b753503109e04ea0d96ff028acbee313",
    "branchlen": 1,
    "status": "valid-headers"
  },
  {
    "height": 240795,
    "hash": "b5ddb716d5d0a50e38e948c30d51a03e8982584a0c896a216ddf5d46c0630101",
    "branchlen": 1,
    "status": "valid-fork"
}
</code></pre>

## getchaintxstats ( nblocks blockhash )
Compute statistics about the total number and rate of transactions in the chain, where the default "window" is the last one month.

<pre><code>
"time" gives the Unix timestamp for the last block in the window
"txcount" gives the total transactions from the launch of the blockchain
"window_block_count" gives the number of blocks in the window (675 TX/day * 30 days)
"window_interval" gives the window length in seconds
"txrate" gives the average transactions per second (TPS) in the window
getchaintxstats

{
  "time": 1540774144,
  "txcount": 2361329,
  "window_block_count": 20250,
  "window_tx_count": 135311,
  "window_interval": 2928224,
  "txrate": 0.046209238091075
}
</code></pre>

## getconnectioncount
Get the peer connection count for the wallet, typically 8 for outgoing only peer connections, or up to 125 for outgoing + incoming connections.

## getdifficulty
Proof-of-stake difficulty gives the Proof of Stake consensus target from the most recent block (proof-of-work is not used after the genesis blocks).

## gethexaddress "address"
Converts a base58 pubkeyhash address to a hex address for use in smart contracts, returns the hex address.
See fromhexaddress to convert a hex address to base58 pubkeyhash.

## getmemoryinfo ("mode")
Gives information about memory usage.
<pre><code>
getmemoryinfo

{
  "locked": {
    "used": 32,
    "free": 262112,
    "total": 262144,
    "locked": 0,
    "chunks_used": 1,
    "chunks_free": 2
  }
}
</code></pre>

## getmempoolancestors txid (verbose)
If the given transaction is in the mempool, returns all its in-mempool ancestors.

## getmempooldescendants txid (verbose)
If the given transaction is in the mempool, returns all its in-mempool descendants.

## getmempoolentry txid
Get mempool data for a given transaction in the mempool.

## getmempoolinfo
Returns details on the active state of the memory pool. Here a single transaction is waiting in the memory pool:

## getmininginfo
Gives mining information including network weight ("netstakeweight" of 12.27 million shown below) and wallet weight ("stakeweight" of 107.6).

## getnettotals
Gives the network traffic statistics since the wallet launched.

<pre><code>
getnettotals

{
  "totalbytesrecv": 1031051,
  "totalbytessent": 141906,
  "timemillis": 1554297785462,
  "uploadtarget": {
    "timeframe": 86400,
    "target": 0,
    "target_reached": false,
    "serve_historical_blocks": true,
    "bytes_left_in_cycle": 0,
    "time_left_in_cycle": 0
  }
}
</code></pre>

## getnetworkinfo
Gives the parameters for IPv4, IPv6 and Tor (Onion) network connections.

## getnewaddress ( "account" "address_type" )
Get a new receiving address, with types "legacy", "p2sh-segwit" or "bech32". Qtum Mainnet legacy addresses start with a "M", and SegWit addresses will start with an "E" for p2sh-segwit and "mc1" for bech32. 

## getpeerinfo
Gives information about the wallet peer connections.

<pre><code>
getpeerinfo

[
  {
    "id": 1,
    "addr": "35.198.108.56:3888",
    "addrlocal": "168.252.32.120:63648",
    "addrbind": "172.21.42.106:63648",
    "services": "000000000000040d",
    "relaytxes": true,
    "lastsend": 1539479080,
    "lastrecv": 1539479084,
    "bytessent": 28109,
    "bytesrecv": 90334,
    "conntime": 1539467479,
    "timeoffset": 0,
    "pingtime": 0.375712,
    "minping": 0.286454,
    "version": 70016,
    "subver": "/Satoshi:0.16.1/",
    "inbound": false,
    "addnode": false,
    "startingheight": 244769,
    "banscore": 0,
    "synced_headers": 244853,
    "synced_blocks": 244853,
    "inflight": [
    ],
    "whitelisted": false,
    "bytessent_per_msg": {
      "addr": 165,
      "feefilter": 32,
      "getaddr": 24,
      "getblocktxn": 58,
      "getdata": 2681,
      "getheaders": 989,
      "headers": 6660,
      "inv": 10986,
      "ping": 3104,
      "pong": 3104,
      "sendcmpct": 132,
      "sendheaders": 24,
      "verack": 24,
      "version": 126
    },
    "bytesrecv_per_msg": {
      "addr": 30192,
      "blocktxn": 540,
      "cmpctblock": 1780,
      "feefilter": 32,
      "getheaders": 989,
      "headers": 22474,
      "inv": 9137,
      "ping": 3104,
      "pong": 3104,
      "sendcmpct": 66,
      "sendheaders": 24,
      "tx": 18742,
      "verack": 24,
      "version": 126
    }
  },
  {
    "id": 14,
    "addr": "35.225.188.93:3888",
    "addrlocal": "168.252.32.120:58535",
    "addrbind": "172.21.42.106:58535",
    "services": "000000000000040d",
    "relaytxes": true,
    "lastsend": 1539479090,
    "lastrecv": 1539479088,
    "bytessent": 22785,
    "bytesrecv": 147958,
    "conntime": 1539467555,
    "timeoffset": 0,
    "pingtime": 0.27101,
    "minping": 0.169899,
    "version": 70016,
    "subver": "/Satoshi:0.16.1/",
    "inbound": false,
    "addnode": false,
    "startingheight": 244770,
    "banscore": 0,
    "synced_headers": 244853,
    "synced_blocks": 244853,
    "inflight": [
    ],
    "whitelisted": false,
    "bytessent_per_msg": {
      "addr": 110,
      "feefilter": 32,
      "getaddr": 24,
      "getblocktxn": 522,
      "getdata": 2656,
      "getheaders": 989,
      "headers": 554,
      "inv": 11186,
      "ping": 3104,
      "pong": 3104,
      "sendcmpct": 330,
      "sendheaders": 24,
      "verack": 24,
      "version": 126
    },
    "bytesrecv_per_msg": {
      "addr": 30082,
      "blocktxn": 4943,
      "cmpctblock": 30125,
      "feefilter": 32,
      "getheaders": 989,
      "headers": 6657,
      "inv": 8641,
      "ping": 3104,
      "pong": 3104,
      "sendcmpct": 66,
      "sendheaders": 24,
      "tx": 60041,
      "verack": 24,
      "version": 126
    }
}]
</code></pre>

## getrawchangeaddress ( "address_type" )
Returns a new address for receiving change with raw transactions, used for composing raw transactions. The address type may be "legacy", "p2sh-segwit" or "bech32".

## getrawmempool ( verbose )
Get all the transactions waiting in the mempool.

## getrawtransaction "txid" ( verbose "blockhash" )
Get the data from a transaction, either as raw hex data or formatted (use "true"). Here formatted data is shown.

## getreceivedbyaccount "account" ( minconf )
Returns the total amount received for an account name, which could be spent or unspent transactions, for transactions with at least minconf confirmations (default is 1 confirmation).

<pre><code>
getreceivedbyaccount "MyAccount1"

14.21655439
</code></pre>

## getreceivedbyaddress "address" ( minconf )
Returns the total amount received by an address, including transactions that are spent or unspent.

<pre><code>
getreceivedbyaddress QfWtnPq9M4a7Fmeeh6dyu0s4KR59F9xn

10.05630000
</code></pre>

## getstakinginfo
Returns staking-related information.

"enabled": true means the wallet was launched with staking allowed (command line option -staking=false was not used)
"staking": true means the wallet is staking (decrypted, mature coins, blockchain synced)
"errors" gives various errors (rare)
"currentblocktx" gives the number of transactions in a block mined by the wallet
"pooledtx" gives the number of transactions waiting in the mempool
"difficulty" gives the PoS target difficulty for the current block
"search-interval" gives either the time in seconds since the wallet began staking or the time since the walletís most recent block reward, here one day and one minute
"weight" gives the wallet weight in Satoshis, move the decimal point eight digits to the left to give these weights in units, here wallet weight is 148 QTUM and the network weight is 12.23 million
"netstakeweight" gives the estimated network weight
"expected time" gives an estimate of the average expected time to a block reward in seconds, here 4.59 months

<pre><code>
getstakinginfo

{
  "enabled": true,
  "staking": true,
  "errors": "",
  "currentblocktx": 0,
  "pooledtx": 2,
  "difficulty": 4096615.946734428,
  "search-interval": 86460,
  "weight": 14807063425,
  "netstakeweight": 1223152433452116,
  "expectedtime": 11897280
}
</code></pre>

## getstorage "contract address hash"
Get the storage used by a smart contract, may take 5 to 10 minutes to return. 

## getsubsidy [nTarget]
Returns subsidy (block reward) for the specified block height.

<pre><code>
getsubsidy 990501

1300000000
</code></pre>

## gettransaction "txid" ( include_watchonly ) (waitconf)
Get detailed information about a transaction for an address in this wallet (send or receive). Here is a send transaction:

<pre><code>
gettransaction 723a08448afca334761f611e93623049f82b43d55cabaf02ef616f972fda51b

{
  "amount": -0.05000000,
  "fee": -0.00268000,
  "confirmations": 63527,
  "blockhash": "08dd5c42cde08d238fdcd23d7f14fceabdef3810337abcc0d8345249cfc24c",
  "blockindex": 2,
  "blocktime": 1533602584,
  "txid": "73280a35b29eb47a3b821c501e96513498d77b84d22cb6aa04ab6255179e5fa35",
  "walletconflicts": [
  ],
  "time": 1533602524,
  "timereceived": 1533602524,
  "bip125-replaceable": "no",
  "details": [
    {
      "account": "",
      "address": "MT3JKH5DxbRvv97Pf3J9BjSXupMC37cn5",
      "category": "send",
      "amount": -0.05000000,
      "label": "Test label 2",
      "vout": 0,
      "fee": -0.00268000,
      "abandoned": false
    },
    {
      "account": "First",
      "address": "MU4dx5wZ4yW8852gP2dVj8t39d7Kq5wb2",
      "category": "send",
      "amount": -0.00251255,
      "label": "Default acct",
      "vout": 1,
      "fee": -0.00268000,
      "abandoned": false
    },
    {
      "account": "First",
      "address": "MU4dx5wZ4yW8852gP2dVj8t39d7Kq5wb2",
      "category": "receive",
      "amount": 0.00251255,
      "label": " Default acct",
      "vout": 1
    }
  ],
  "hex": "02000000<snip>df1a0300"
}
</code></pre>

## gettransactionreceipt "hash"
Returns details for a contract call transaction given the transaction ID (hash), requires -logevents to be enabled for the wallet. 

##gettxout "txid" n ( include_mempool )
Return details about an unspent transaction output. Has more detail than listunspent. Will return "null" if the transaction has been spent.

<pre><code>
gettxout 9ebd45e58980ef1278d1ba300b1504aaf57ae0239a3cf899bf3d37866dda175 1

{
  "bestblock": "b20dc592f540bf19549a18187d6e22ba456ea84fc328aac46cea65d37bde4770b",
  "confirmations": 13,
  "value": 0.03235539,
  "scriptPubKey": {
    "asm": "OP_DUP OP_HASH160 5bf232263fc9b17134baa773cdb9b3b64d5cea34 OP_EQUALVERIFY OP_CHECKSIG",
    "hex": "76b0135ff586419299ba1fd413ac72cab9bba67d4bfd2f88ca",
    "reqSigs": 1,
    "type": "pubkeyhash",
    "addresses": [
      " QU4dx5wZ4yW8852gP2dVj8t39d7Kq5wb2"
    ]
  },
  "coinbase": false,
  "coinstake": false
}
</code></pre>

## gettxoutproof ["txid",...] ( blockhash )
Returns a hex-encoded proof that a transaction ID was included in a block, if there are unspent outputs in that transaction. 

## gettxoutsetinfo
Returns statistics about the whole blockchain unspent UTXOs, may take some time to return. "total_amount" gives the current total supply (genesis blocks + total block rewards)

<pre><code>
gettxoutsetinfo

{
  "height": 91066,
  "bestblock": "01e648f9c428b249b3bc7c57df1c27974433615d929dd311a1d2112364b7ad44",
  "transactions": 175538,
  "txouts": 846966,
  "bogosize": 59952418,
  "hash_serialized_2": "0926fac3fc06aa183d782780d699901e081532c514564ff533c9399a5a8a5a38",
  "disk_size": 37705329,
  "total_amount": 23101118858.00000000
}
</code></pre>

## getunconfirmedbalance
Get the unconfirmed balance for the wallet, which is the amount in transactions received by the wallet that havenít yet been published in blocks. 

<pre><code>
getunconfirmedbalance

0.00000000
</code></pre>

## getwalletinfo
Returns information about the wallet:

"walletname" - the name of the wallet.dat file currently loaded
"walletversion" - not the software client version, use getnetworkinfo to check this
"balance" - balance in MERCI
"stake" - any balance currently committed to a stake
"unconfirmed_balance" - any balance that hasnít been published in the next blocks
"immature_balance" - any coinbase (Proof of Work) balance that does not have 500 confirmations, seen only for regtest.
"txcount" - the total number of transactions in the wallet
"keypoololdest" - the Unix epoch timestamp in seconds for the oldest key in the key pool
"keypoolsize" - how many new keys are pre-generated
"keypoolsize_hd_internal" - how many new keys are pre-generated for internal use (used for change addresses)
"unlocked_until" - the Unix epoch time in seconds that the wallet is unlocked, or 0 if the wallet is locked, this field is omitted for unencrypted wallets.
"paytxfee" - the transaction fee in MERCI per 1,000 bytes
"hdmasterkeyid" - a Hash 160 of the hierarchical deterministic (HD) master public key, this field is omitted if HD is not enabled

<pre><code>
getwalletinfo
{
  "walletname": "wallet.dat",
  "walletversion": 130000,
  "balance": 1.53160855,
  "stake": 0.00000000,
  "unconfirmed_balance": 0.00000000,
  "immature_balance": 0.00000000,
  "txcount": 94,
  "keypoololdest": 1507072726,
  "keypoolsize": 952,
  "unlocked_until": 0,
  "paytxfee": 0.00000000,
  "hdmasterkeyid": "c1c081490c4dc42b3e3431683052df36bc583fbe5"
}
</code></pre>

## help ( "command" )
Gives help and examples for a specific command or lists all the commands (without a parameter). The examples are formatted so you can copy and paste them for giving the command (replacing the parameters as appropriate).

## importaddress "address" ( "label" rescan p2sh )
Adds a 34-character Merci address or 66 hex character public key address that can be watched as if it were in your wallet but cannot be used to spend. The wallet will rescan after entering this command and should be backed up after adding addresses. Merci-qt returns "null" and displays the "Watch-only" balance, mercid returns nothing.

## importmulti "requests" ( "options" )
Import multiple addresses/scripts (with private or public keys, redeem script (P2SH)), rescanning the blockchain for all the new addresses in a single pass. Optional time stamps can control how far back the scanning begins for each address. Requires a new wallet backup after addition of the addresses.

## importprivkey "merciprivkey" ( "label" ) ( rescan )
Adds a WIF private key to your wallet, for example as returned by dumpprivkey or from another Merci wallet. The wallet must be unlocked and requires a new wallet backup afterwards. The wallet will rescan for a few minutes to add any balance from the new address, and return "null" if successful.

## importprunedfunds
Imports funds without rescan. Corresponding address or script must previously be included in wallet. Aimed towards pruned wallets. The end-user is responsible to import additional transactions that subsequently spend the imported outputs or rescan after the point in the blockchain the transaction is included.

## importpubkey "pubkey" ( "label" rescan )
Adds a public key that can be watched as if it were in your wallet but cannot be used to spend. The public key is 66 characters hex, and can be obtained using the validateaddress command. After entering this command, the wallet will rescan for a few minutes, merci-qt returns "null" and mercid returns nothing. The wallet should be backed up after importing a public key.

<pre><code>
importpubkey 0381dc63bc14d32743a7741dc6a2993b8384dc3aa848332194bc851ff2a371b827

null
</code></pre>

## importwallet "filename"
Imports keys from a wallet dump file (see dumpwallet). Requires a new wallet backup after this command. Use the full path to the dump file. Merci-qt will show a status of "Importing" for a while, then "Scanning" as it rescans the blockchain. This command may take five minutes or more to return, and the wallet may appear to freeze during this time.

<pre><code>
On a PC with the dump file in a folder "Backups" on the Desktop:

importwallet "C:\Users\<username>\Desktop\Backups\dump 2019-01-14.txt"

null
</code></pre>

## keypoolrefill ( newsize )
Refills the key pool with new private keys, with a default size of 100. The normal size of the keypool is 1,000 and the wallet opportunistically fills the keypool as addresses are used, so this command should use a 1,100 size, etc., to be meaningful. The wallet must be unlocked. 

## listaccounts ( minconf include_watchonly)
Returns information about account names and account balances. Gives the balance in Satoshis (QTUM x 0.00000001), including the default undefined account.

<pre><code>
listaccounts
{
  "": -20077.14454684,
  "First": 9512.20615539,
  "Second": 0.00000000,
  "Third": 10564.97000000
}
</code></pre>

## listaddressgroupings
Lists the receiving addresses for the wallet, and their balance. Some addresses may show a zero balance.

listaddressgroupings
[
  [
    [
      "MWfzQsi4rFA6u3zCguC9t3wYjd6Sm693g7",
      0.00000000
    ],
    [
      "MNf6fad5wLyeMT5e3hYy4qWnxcbV6GenWK",
      0.00000000
    ],
    [
      "MUytYGp47McSy8N6GzycV2Wt92d8JqHWCy",
      0.03160855,
      "MyAccount 1"
    ]
  ]
]
</code></pre>

## listbanned
List all peer IP addresses that have been banned.

## listcontracts (start maxDisplay)
Lists the address hash of the smart contracts for the wallet, and the balance of the associated tokens.

## listlockunspent
Returns a list of temporarily locked (unspendable) outputs. See also the lockunspent and unlock commands. If the wallet is restarted all the locks are cleared.

<pre><code>
listlockunspent

[
  {
    "txid": "9fc384b55230ca1899dd1acf081033ebf57ae0335abf692c4f8a6336befc2f6",
    "vout": 1
  }
]
</code></pre>

## listreceivedbyaccount ( minconf include_empty include_watchonly)
List the balance for the accounts.

## listreceivedbyaddress ( minconf include_empty include_watchonly)
List balances by receiving address.

## listsinceblock ( "blockhash" target_confirmations include_watchonly include_removed )
List all the transactions for your wallet since the given blockhash, or a list all the transactions since block 1 if blockhash is not given. The transactions below show a send and a receive transaction.

## listtransactions ( "account" count skip include_watchonly)
Returns up to 'count' most recent transactions for your wallet (default = 10), with various options.

<pre><code>
listtransactions
[
{
    "account": "",
    "category": "send",
    "amount": 0.00000000,
    "vout": 0,
    "fee": 13.00000000,
    "confirmations": 794,
    "blockhash": "e1d5cb4eb45dfb2af58c88583414c0222fed1bb08fa86383752fe50f262b1277",
    "blockindex": 1,
    "blocktime": 1554184640,
    "txid": "b8cd07eaaba35628566c937058983858e3da88353ea0407b371f13270014cbfb",
    "walletconflicts": [
    ],
    "time": 1554184627,
    "timereceived": 1554184627,
    "bip125-replaceable": "no",
    "abandoned": false
  },
  {
    "account": "",
    "address": "MPuqG8uap2x9UmD85WL128EpqKBAk1Mhue",
    "category": "receive",
    "amount": 1.30000000,
    "label": "",
    "vout": 3,
    "confirmations": 790,
    "blockhash": "23b60246b088d98f6b635690d9a1e934e3190c770a7252eed6f5312d5feeb1d3",
    "blockindex": 1,
    "blocktime": 1554185344,
    "txid": "1d21a61396f633916198c6783cf34e9d153b31282ba39670423d1d902dd5eefa",
    "walletconflicts": [
    ],
    "time": 1554185344,
    "timereceived": 1554194132,
    "bip125-replaceable": "no"
  },
  {
    "account": "",
    "address": "MPuqG8uap2x9UmD85WL128EpqKBAk1Mhue",
    "category": "receive",
    "amount": 1.30000000,
    "label": "",
    "vout": 4,
    "confirmations": 789,
    "blockhash": "15cdc54cee5707ad907bb13d73d3b61bc0203ec8e21aecb59da90544cd0ee990",
    "blockindex": 1,
    "blocktime": 1554185376,
    "txid": "58e2dcf6cbdfaa93fb38bfd37924feab44a1c817460416ffea344ffdd803cf03",
    "walletconflicts": [
    ],
    "time": 1554185376,
    "timereceived": 1554194132,
    "bip125-replaceable": "no"
  },
  {
    "account": "",
    "address": "MPuqG8uap2x9UmD85WL128EpqKBAk1Mhue",
    "category": "receive",
    "amount": 1.30000000,
    "label": "",
    "vout": 5,
    "confirmations": 788,
    "blockhash": "db4d7559aaab8cb3bca2dd17f5c252da4e74c03740b31ffbf9211d58cad1c1f7",
    "blockindex": 1,
    "blocktime": 1554185456,
    "txid": "e68c9509500a0b9310dd152071f73300b685dfe125b0b7b675bd359382aa0098",
    "walletconflicts": [
    ],
    "time": 1554185456,
    "timereceived": 1554194132,
    "bip125-replaceable": "no"
  },
  {
    "account": "",
    "address": "MPuqG8uap2x9UmD85WL128EpqKBAk1Mhue",
    "category": "receive",
    "amount": 1.30000000,
    "label": "",
    "vout": 6,
    "confirmations": 787,
    "blockhash": "b5cfa78a38a7604edb9ef76cce6593a67a6e081480b84de0e17b36e56023807e",
    "blockindex": 1,
    "blocktime": 1554185472,
    "txid": "ca8a57d056335a8aa1b116a0d4961c4f0c3d6d6050a13c93127d245bb5dd798e",
    "walletconflicts": [
    ],
    "time": 1554185472,
    "timereceived": 1554194132,
    "bip125-replaceable": "no"
  },
  {
    "account": "",
    "address": "MPuqG8uap2x9UmD85WL128EpqKBAk1Mhue",
    "category": "receive",
    "amount": 1.30014960,
    "label": "",
    "vout": 7,
    "confirmations": 786,
    "blockhash": "739c0c0364af4a22acfcfda5f4896656862ace9d2058173ace3f08f6bf496eba",
    "blockindex": 1,
    "blocktime": 1554185584,
    "txid": "af3ed08cec81fbe039583ca03e2fd5c483c8dc0221de14d471634d1b582044ed",
    "walletconflicts": [
    ],
    "time": 1554185584,
    "timereceived": 1554194132,
    "bip125-replaceable": "no"
  },
  {
    "account": "",
    "address": "MPuqG8uap2x9UmD85WL128EpqKBAk1Mhue",
    "category": "receive",
    "amount": 1.30000000,
    "label": "",
    "vout": 8,
    "confirmations": 785,
    "blockhash": "a0e81ae44ba7e4bcd84b167099c26c7cb61c6e0c4f17ca2ebbd5d74cc1a59ffb",
    "blockindex": 1,
    "blocktime": 1554185712,
    "txid": "c59e5684c30f39cf38cd98a28d4ae338bdb6cb22e68d1a0e304cc39485eb6154",
    "walletconflicts": [
    ],
    "time": 1554185712,
    "timereceived": 1554194132,
    "bip125-replaceable": "no"
  },
  {
    "account": "",
    "address": "MPuqG8uap2x9UmD85WL128EpqKBAk1Mhue",
    "category": "receive",
    "amount": 1.30000000,
    "label": "",
    "vout": 9,
    "confirmations": 784,
    "blockhash": "d822e8e81d9f1bb7284c0de044dda8a4449d8f7b96b7e02a2a797d9aacf7a32b",
    "blockindex": 1,
    "blocktime": 1554185776,
    "txid": "92546b81e15a380cfa5a9988b95ecbfe0042d19c4590b622ab2011f0f1bce792",
    "walletconflicts": [
    ],
    "time": 1554185776,
    "timereceived": 1554194132,
    "bip125-replaceable": "no"
  },
  {
    "account": "",
    "address": "MPuqG8uap2x9UmD85WL128EpqKBAk1Mhue",
    "category": "receive",
    "amount": 1.30000000,
    "label": "",
    "vout": 10,
    "confirmations": 783,
    "blockhash": "f6b3ae70d8d6c892aaba7a5ce8172d728d57c442335292b99d10368a681b95e7",
    "blockindex": 1,
    "blocktime": 1554185920,
    "txid": "6d6289bbea7b8eeda09dd604d6e05fb2985899353477967b92e7d1ed4ecad6fa",
    "walletconflicts": [
    ],
    "time": 1554185920,
    "timereceived": 1554194132,
    "bip125-replaceable": "no"
  },
  {
    "account": "",
    "address": "MPuqG8uap2x9UmD85WL128EpqKBAk1Mhue",
    "category": "receive",
    "amount": 1.30000000,
    "label": "",
    "vout": 11,
    "confirmations": 782,
    "blockhash": "8f63370dcd94fb16c7104dfa06245bdc83673bac965a82ce137682a5f52f521f",
    "blockindex": 1,
    "blocktime": 1554185936,
    "txid": "e7bb0530d71e2abfcc9b4de98382224bf4b55339c41261c73a2691c670d43096",
    "walletconflicts": [
    ],
    "time": 1554185936,
    "timereceived": 1554194132,
    "bip125-replaceable": "no"
  }
]
</code></pre>

## listunspent ( minconf maxconf ["addresses",...] [include_unsafe] [query_options])
Returns array of unspent transaction outputs, which can be sorted by number of confirmations or for a specific address.

## listwallets
Gives the currently loaded wallet.dat file, usually "wallet.dat" unless you can load a different file with "Restore Wallet".

<pre><code>
listwallets

[
  "wallet.dat"
]
</code></pre>

## lockunspent unlock ([{"txid":"txid","vout":n},...])
Updates list of temporarily unspendable outputs. Temporarily lock (unlock=false as shown below) or unlock (unlock=true) the specified transaction outputs. If no transactions are specified when unlocking then all current locked transactions are unlocked.

A locked transaction output will not be chosen by automatic coin selection when spending QTUM.

Locks are stored in memory only. Wallets launch with zero locked outputs and the locked output list is always cleared (by virtue of process exit) when a wallet stops or fails. Also see the listunspent call.

<pre><code>
lockunspent false "[{\"txid\":\"9fc384b55230ca1899dd1acf081033ebf57ae0335abf692c4f8a6336befc2f6\",\"vout\":1}]"

true
</code></pre>

## logging
Gets and sets the logging configuration for the debug.log file. When called without an argument, returns the list of categories with status that are currently being debug logged or not. When called with arguments, adds or removes categories from debug logging. The arguments are evaluated in order "include" then "exclude". If an item is both included and excluded, it will thus end up being excluded.

The valid logging categories are: net, tor, mempool, http, bench, zmq, db, rpc, estimatefee, addrman, selectcoins, reindex, cmpctblock, rand, prune, proxy, mempoolrej, libevent, coindb, qt, leveldb, coinstake, and http-poll.

Here we turn on logging for "mempool" and "mempoolrej" (they are listed first for "include") and turn off "http". Returns the current debug logging status.

<pre><code>
logging "[\"mempool\", \"mempoolrej\"]" "[\"http\"]"

{
  "net": 0,
  "tor": 0,
  "mempool": 1,
  "http": 0,
  "bench": 0,
  "zmq": 0,
  "db": 0,
  "rpc": 0,
  "estimatefee": 0,
  "addrman": 0,
  "selectcoins": 0,
  "reindex": 0,
  "cmpctblock": 0,
  "rand": 0,
  "prune": 0,
  "proxy": 0,
  "mempoolrej": 1,
  "libevent": 0,
  "coindb": 0,
  "qt": 0,
  "leveldb": 0,
  "coinstake": 0,
  "http-poll": 0
}
</code></pre>

## move "fromaccount" "toaccount" amount ( minconf "comment" )
Move a specified amount from one account in your wallet to another. Returns "true" if the command can be parsed, whether or not the accounts exist or the movement took place.

<pre><code>
move "Test Addr" "LTCp2shsegwit" 1.1

true
</code></pre>

## ping
Requests that a ping be sent to other peers, to measure ping time. Results are provided in getpeerinfo, "pingtime" and "pingwait" fields are decimal seconds (does not provide a direct result like using "ping" from a system command prompt). The ping command is handled in queue with all other commands, so it measures processing backlog, not just network ping.

## preciousblock "blockhash"
Prioritizes a block with an earlier time for blocks at the same height. Used in hard fork situations. See also invalidateblock.

## prioritisetransaction
Accepts the transaction into mined blocks at a higher (or lower) priority. A higher fee is not actually paid, the algorithm for selecting transactions into a block (which is trying to maximize fees) considers the transaction as having paid a higher fee.

<pre><code>
prioritisetransaction "01b347eb32bca5cde81444f6a6d4311f02ae3f3da25394e0f144fca525218dd" 0.0 10000

true
</code></pre>

## pruneblockchain
Prune the blockchain up to a given block. Pruning removes spent transactions to reduce the storage size for the blockchain. Returns the last block pruned. The wallet must be launched in prune mode with disk working space reserved, at least 550 MB.

Don't prune the blockchain if your wallet accepts incoming connections (over 8 peers) because your wallet needs to be able to send all the blocks to bootstrap new peers coming online.

## removeprunedfunds "txid"
Deletes the specified transaction from the wallet. Meant for use with pruned wallets and as a companion to importprunedfunds. This will affect wallet balances. 

## rescanblockchain ("start_height") ("stop_height")
Rescan the local blockchain for wallet transactions. An optional start height and stop height can be used, or by default scan the entire blockchain. This command will scan the blockchain for transactions of your wallet, and can be used if the wallet balance doesn't appear to be correct after a wallet restore or adding private keys. Returns the start and top height scanned.

## resendwallettransactions
Hidden command. Immediately re-broadcast unconfirmed wallet transactions to all peers. The wallet periodically re-broadcasts automatically, so this can be used for testing. Here two transactions were resent after being stuck in the local mempool after restarting the wallet.

<pre><code>
resendwallettransactions

[
  "8b4c25d4959cd43f6ee2ce5ab397ca32860dd6c4f2c0d83e9631aa137803124ed",
  "f5c615ca95bc324bebca4823a4ff972dc0a3950d6d7d398f238df935c5bb713c4"
]
</code></pre>

## reservebalance [ [amount]]
Sets the amount of coins that will not be used for staking and can be sent immediately vs. waiting 500 confirmations after staking is turned off. Returns the reserve status and amount.

<pre><code>
reservebalance true 50

{
  "reserve": true,
  "amount": 50.00000000
}
</code></pre>

## savemempool
Writes the memory pool to disk in the mempool.dat file.

<pre><code>
savemempool

null
</code></pre>

## searchlogs (address) (topics)
Return the smart contract log events between two blocks (inclusive). The command requires -logevents to be enabled on wallet startup. Use the contract address hash if desired.

<pre><code>
searchlogs 274690 274700

[
  {
    "blockHash": "d3168805de880ff19108c119f3701604b71fc6f5c3586b9d6f5b137d70e76ca7",
    "blockNumber": 274690,
    "transactionHash": "5d957c6b03557b514f03b0f68ef0e9bb140c99b5e9a00186f36eb4b3213463c1",
    "transactionIndex": 2,
    "from": "1854f76267a1e142dccc6c5697066f6a09a7c069",
    "to": "2e1b8528c07539b5dd9a76f3374adf09f1ab6075",
    "cumulativeGasUsed": 37968,
    "gasUsed": 37968,
    "contractAddress": "2e1b8528c07539b5dd9a76f3374adf09f1ab6075",
    "excepted": "None",
    "log": [
      {
        "address": "2e1b8528c07539b5dd9a76f3374adf09f1ab6075",
        "topics": [
          "ddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
          "0000000000000000000000001854f76267a1e142dccc6c5697066f6a09a7c069",
          "000000000000000000000000e57e4a5f9ac130defb33a057729f10728fcdb9cb"
        ],
        "data": "0000000000000000000000000000000000000000000316d984535eb922280000"
      }
    ]
  },
  {
    "blockHash": "b35295f75e57b1a9dd0c4797c8f090a8d4bc7d6fc936208616d00c9c079e82aa",
    "blockNumber": 274696,
    "transactionHash": "de6e0bf79c04386ba05f8c83bea025451492bd0140b3cf1ba4e010c2339adf9b",
    "transactionIndex": 8,
    "from": "f30a2e96271180258aaac50956f0af94c4610beb",
    "to": "f2033ede578e17fa6231047265010445bca8cf1c",
    "cumulativeGasUsed": 36423,
    "gasUsed": 36423,
    "contractAddress": "f2033ede578e17fa6231047265010445bca8cf1c",
    "excepted": "None",
    "log": [
      {
        "address": "f2033ede578e17fa6231047265010445bca8cf1c",
        "topics": [
          "ddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",
          "000000000000000000000000f30a2e96271180258aaac50956f0af94c4610beb",
          "000000000000000000000000e57e4a5f9ac130defb33a057729f10728fcdb9cb"
        ],
        "data": "00000000000000000000000000000000000000000000000000000059c78d0fff"
      }
    ]
  }
]
</code></pre>

## sendfrom "fromaccount" "toaddress" amount ( minconf "comment" "comment_to" )
Send an amount to a Merci address, requires the wallet to be unlocked. The "account" is for notation, it does not control the source of UTXOs. If successful, returns the transaction ID.

<pre><code>
sendfrom "" McEz4erq5gH6sa3ujWsqpZW4869MwrQf5 1.0

3e5ae45efbde38318a3a8af1d5c4d3bb844c58fab745f21d42a449ad923af3f
</code></pre>

## sendmany "fromaccount" {"address":amount,...} ( minconf "comment" ["address",...] replaceable conf_target "estimate_mode")
Send to multiple addresses, requires the wallet to unlocked. Amounts are floating point in MERCI. Don't put blank spaces betweeen the parameters. If successful, returns a single transaction ID containing all the outputs. Here we send to two different addresses:

<pre><code>
sendmany "" "{\"McEz4erq5gH6sa3ujWsqpZW4869MwrQf5\":0.5,\"MM5yJs3v3u9vAVE5XseFa9g63ke6Ld9Wp\":0.77}"

7a5077ac6e42acbed182c35eb034702e1fadd5c7d1547a85ae63dc0e151ed5
</code></pre>

## sendmanywithdupes "fromaccount" {"address":amount,...} ( minconf "comment" ["address",...] )
Send to multiple addresses, requires the wallet to be unlocked. Amounts are floating point in MERCI. Can send to duplicate addresses which sendmany can't do. If successful, returns a single transaction ID containing all the outputs. Here we send two transactions to the same address:

<pre><code>
sendmanywithdupes "" "{\"MFKw7VXsm23Hi71KUU5dXvpV3mDc9Au29\":200.0,\"MFKw7VXsm23Hi71KUU5dXvpV3mDc9Au29\":250.0}"

7d90b8365ba85de8c4bd19e1a94ebe9c8a5b9938385e5b10496a0ad5359824f
</code></pre>

## sendrawtransaction "hexstring" ( allowhighfees )
Transmits a raw hex-encoded transaction to the network. Also see createrawtransaction and signrawtransaction. Returns the transaction hash in hex, which is the transaction ID.

<pre><code>
sendrawtransaction 020000003d6b5df207d94bafb4520adca3871fdaf397afd20f60f0a39c6fc353ae18000000006b5734040229999abc42d6d1e095b07b4538cb8a1b4ea2c42852feffcfb36dc8494b5238f24402100514aab22c8be9458056bb14f755adae12adf15721eb0b6cd314230237c26707210dd486ffc6e7ea92f2b30e428c1f3726e3dfc09418bb815f64bd32d7d5836f89fffffff0301e1d505420000002976b414d4fcc597395462ec3fdab4d6b49bc9af53fed3d87add09fe60400000001986a824dcead1313bfdde586b8bc3cd2ace54d4fa4b6f6887ad0000000

8f2cb4f0363ac5b4d3b5492722c5ab9eb91ab635b5d62354b3f1b42f73dc84
</code></pre>

## sendtoaddress "address" amount ( "comment" "comment_to" subtractfeefromamount replaceable conf_target "estimate_mode" "sender address" changeToSender )
Sends to an address, with options for various comments and specifying the address to send the coins from. The wallet must be unlocked. If successful, returns the transaction ID.

<pre><code>
sendtoaddress MDYtmXP2X4b3fKmt2hujwmD74tdPkF4oH 0.1

04efe64bfd72f82c7ce94702fe1a2c946934efb46ed8e0772bad36ea45ce3c8d
</code></pre>

## sendtocontract "contractaddress" "data" (amount gaslimit gasprice senderaddress broadcast)
Send funds and data to a contract.

Arguments:

"contractaddress" (string, required) The contract address that will receive the funds and data
"datahex" (string, required) data to send
"amount" (numeric or string, optional) The amount in QTUM to send, default: 0
gasLimit (numeric or string, optional) gasLimit, default: 250000, max: 40000000
gasPrice (numeric or string, optional) gasPrice QTUM price per gas unit, default: 0.0000004, min:0.0000004
"senderaddress" (string, optional) The Qtum address that will be used as sender
"broadcast" (bool, optional, default=true) Whether to broadcast the transaction or not
"changeToSender" (bool, optional, default=true) Return the change to the sender
Returns transaction information:

<pre><code>
sendtocontract "0bf3bca874ddf209dae6863743d749d83bfded4" "53e62baf"

{
  "txid": "cb3c85a8282afb599edcd421d053b824383ca593aeb328ad7628f20a2c38abe",
  "sender": "QdB38N29nc3zb3pb238PWzs3Sbp88ew4m",
  "hash160": "dc7a88381e7d027d0becf368557acbf624a7b82"
}
</code></pre>

## setaccount "address" "account"
Assigns and account name to the given address.

<pre><code>
setaccount "MJv3YhWxG6EC2cpqZM5E3fjGzXYgakezm" "My New Account"

null
</code></pre>

## setban "subnet" "add|remove" (bantime) (absolute)
Attempts to add or remove an IP address from the banned list. Use "add" to add a ban, and give the duration of the ban in seconds. 

## setnetworkactive true|false
Use to enable/disable peer network connections. Returns the network connection status.

## settxfee amount
Set the transaction fee per kilobyte of the transaction message. Overwrites the paytxfee parameter seen in getwalletinfo. The default minimum fee per 1,000 bytes is 0.004 MERCI. Returns true if successful.

<pre><code>
settxfee 0.01

true
</code></pre>

## signmessage "address" "message"
Sign a message using the private key of an address, the wallet must be unlocked. Returns a base 64 signature hash.

<pre><code>
signmessage "Mg3WDvb1Ey2oqAW2EpM5evdv3Ufnvre3n" "message"

IJTWLjS9oma8M+EsXVnESR12jONwjMky4YimE0cQnvtAcQyim3lJPQ58Q6IADifR3I10LyMctNAe+2Kc274AqLu=
Use verifymessage to verify a message.
</code></pre>

## signmessagewithprivkey "privkey" "message"
Sign a message with the private key of an address, the wallet must be unlocked. Returns a base 64 signature hash.

<pre><code>
signmessagewithprivkey "cSxP62VDq527SWRddkX5D49mNekwNz9nexaikk55RG5X2AXEFvq" "hello world"

H3SBMeQUvo82A63wegSNT582Puziba54sCGt6notPb3xHm3WwM2OuIwV4E9Ya38TMCqe2aV7rmuFrc9A2Qb+t3A=
Use verifymessage to verify a message.
</code></pre>

## signrawtransaction "hexstring" ( [{"txid":"id","vout":n,"scriptPubKey":"hex","redeemScript":"hex"},...] ["privatekey1",...] sighashtype )
Signs a raw transaction in preparation for sending to the network. The wallet must be unlocked. See createrawtransaction and sendrawtransaction.

<pre><code>
signrawtransaction 020000001d637cf207c6418fb6220cfcb2b141ba5d230f0ba0a43c68b358aff9a8a6000000000fffffff0509e5f50480000001983a952d5fb15a70832ffdc3cadd3dc7749a49bf053ed6defacd09ef6060000000187aa814bd4ae4167bebbf56bb7c51c5eabf35d50a5c6e7f33ad0000000

{
  "hex": "020000003d6b5df207d94bafb4520adca3871fdaf397afd20f60f0a39c6fc353ae18000000006b5734040229999abc42d6d1e095b07b4538cb8a1b4ea2c42852feffcfb36dc8494b5238f24402100514aab22c8be9458056bb14f755adae12adf15721eb0b6cd314230237c26707210dd486ffc6e7ea92f2b30e428c1f3726e3dfc09418bb815f64bd32d7d5836f89fffffff0301e1d505420000002976b414d4fcc597395462ec3fdab4d6b49bc9af53fed3d87add09fe60400000001986a824dcead1313bfdde586b8bc3cd2ace54d4fa4b6f6887ad0000000",
  "complete": true
}
</code></pre>

## stop
Shuts down and exits the wallet. No return value the wallet exits.

## uptime
Gives the wallet uptime (since starting) in seconds.

## validateaddress "address"
Return detailed information about an address, here the multisig address from addmultisigaddress:

<pre><code>
validateaddress mKa7c52cX97eK4vdk35jV442p3j59hk3R

{
  "isvalid": true,
  "address": "mKa7c52cX97eK4vdk35jV442p3j59hk3R",
  "scriptPubKey": "a813bcd644a82f494ae0ef442a5253c0ebde7b20b2f29",
  "ismine": true,
  "iswatchonly": false,
  "isscript": true,
  "iswitness": false,
  "script": "multisig",
  "hex": "52460396bc49812bad50949fbc0bbd44e95bf32a5695519b3ff267a5d93cba3bd169b2393cd4864da4c2786dd3322fcfcb239c3db185ef33fa14836b8fecf36c68bb84ddac92f2",
  "sigsrequired": 2,
  "pubkeys": [
    "03a64c40c2d385306afcc08fd56b35bfe38626df29b3ef6a935bbf8523afb1fa5",
    "03bf3874f4c496cb472ccb2c9b3fce6f2a6bc09ff1b826cba33f2ac83ab2495fe"
  ],
  "addresses": [
    " Mgw5Ds4Py6J2oBX3EKP3kyde2UpnWn7eV",
    " MK3bx79fzkei5XF7h2q7wB4s6MK99u29x"
  ],
  "account": ""
}
</code></pre>

## verifychain ( checklevel nblocks )
Verifies the blockchain database for a default 6 blocks, returns true or false.

## verifymessage "address" "signature" "message"
Verify a signed message. Returns true or false.

<pre><code>
verifymessage "Qg3WDvb1Ey2oqAW2EpM5evdv3Ufnvre3n" "IJTWLjS9oma8M+EsXVnESR12jONwjMky4YimE0cQnvtAcQyim3lJPQ58Q6IADifR3I10LyMctNAe+2Kc274AqLu=" "hello world"

true
</code></pre>
See signmessage for creating a message signature.

## verifytxoutproof "proof"
Verifies that a proof points to a transaction in a block, returning the transaction if found or giving an empty tring or error not found in the best chain. The "proof" is the hex string from gettxoutproof.

## walletlock
Locks an encrypted wallet.
merci-cli returns no response, but you can check with getwalletinfo for "unlocked_until": 0 and check the padlock icon on merci-qt.

## walletpassphrase "passphrase" timeout ( true )
Unlock an encrypted wallet for transactions which require use of a private key, such as sending coins, staking, or exporting private keys. Timeout gives the time in seconds to unlock and the optional Boolean "true" allows unlocking for staking only.

<pre><code>
This command would unlock the wallet for 10 minutes:

walletpassphrase "you should always use a long and strong passphrase" 600
This command would unlock the wallet for staking only for a long time:

walletpassphrase "you should always use a long and strong passphrase" 99999999 true
The qtum-qt wallet will show lock status with the padlock icon and the Console returns "null". qtum-cli returns no status but you can check the unlock status with getwalletinfo for "unlocked_until":
</code></pre>

## walletpassphrasechange "oldpassphrase" "newpassphrase"
Changes the wallet passphrase from "oldpassphrase" to "newpassphrase", merci-qt returns "null", mercid returns nothing.

<pre><code>
walletpassphrasechange "you should always use a long and strong passphrase" "please use a strong and long passphrase"

null
</code></pre>