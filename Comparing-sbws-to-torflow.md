# Live network comparisons

These are old. Ignore.

- Moria's v3bw file can be downloaded [here](https://www.seul.org/~arma/bwscan.V3BandwidthsFile)
- My sbws's v3bw file can be generated with `sbws -d ~/run/sbws-live-02 generate`

Better:

- sbws vs moria, sorted by sbws: https://share.riseup.net/#-W_zqcv-08AX4SnOgTatUw
- sorted by moria: https://share.riseup.net/#URXp6NccZHEhOPFJQcfO4w

Given the latest data from moria and the latest data from my sbws client running on ln5's VM (with sbws server in Canada), I get the following graphs.

- With sbws scaling its results with a budget of 7500 bandwidth units per relay: https://share.riseup.net/#hV53DA8XBtmiEajKlbMfzA
- Without scaling: https://share.riseup.net/#5orp895po6OCna-_0xMe1g

Those links will allegedly die in about week. Today is 12 April 2018.

Torflow looks a lot like itself. Three bwauths havethe same curve. https://share.riseup.net/#4y1cUu2q3fUlXKq11F5HLg

Same graph, but with sbws too. https://share.riseup.net/#lPGcIrgHp3ftnvTHUKqOKg

URLs for getting v3bw files from all the bwauths can be found in [this script](https://github.com/tomrittervg/bwauth-tools/blob/master/download_files.py) from tjr. If you run the script directly, faravahar should be commented out.