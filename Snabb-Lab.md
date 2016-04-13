Servers devoted to the Snabb Switch project and usable by all known developers.

Want to be a known developer? Sure! Just edit the [chur NixOS configuration](https://github.com/SnabbCo/snabblab-nixos/blob/master/chur-configuration.nix) with your user and send a pull request. No fuss.

## Guidelines

- Feel at home. These servers are here for you to play with and enjoy.
- Check with the mailing list before making global changes. (Not everybody wants your ultimate zsh config!)
- Don't keep precious data on the servers. We might want to reinstall them at short notice.

## Servers

Name | Purpose | SSH | Xeon model | NICs
---- | ------- | -------- | -------- | ------ | ----
lugano-1 | General use | lugano-1.snabb.co | E3 1650v3 | 2 x 10G (82599), 4 x 10G (X710), 2 x 40G (XL710)
lugano-2 | General use | lugano-1.snabb.co | E3 1650v3 | 2 x 10G (82599), 4 x 10G (X710), 2 x 40G (XL710)
lugano-3 | General use | lugano-1.snabb.co | E3 1650v3 | 2 x 10G (82599), 2 x 100G (ConnectX-4)
lugano-4 | General use | lugano-1.snabb.co | E3 1650v3 | 2 x 10G (82599), 2 x 100G (ConnectX-4)
davos | Continuous Integration tests & driver development | lab1.snabb.co port 2000 | 2x E5 2603 | Diverse 10G/40G: Intel, SolarFlare, Mellanox, Chelsio, Broadcom. Installed upon request.
grindelwald | Snabb NFV testing | lab1.snabb.co port 2010 | 2x E5 2697v2 | 12 x 10G (Intel 82599)
interlaken | Haswell/AVX2 testing | lab1.snabb.co port 2030 | 2x E5 2620v3 | 12 x 10G (Intel 82599)

## Get started

You are welcome to play, test, and develop on `chur.snabb.co` (and `jura.snabb.co`). Once your SSH key is authorized (above) you can create a private account like this:

    ssh lugano-1.snabb.co           # Login to one of the generic Lugano servers
    useradd -G sudo -m myusername   # Create account
    su - myusername                 # and now you are in business

See all available ports with `lspci | grep 10-Gigabit`.

The NICs are dual port cards and the ports of each card are cabled together. So PCI address 0000:xx:00.{0,1} are connected to each other.

(The NICs also have a hardware loop back mode that ca be handy for testing "real" traffic even with only one port and unknown cabling.)

## Thanks

We are grateful to [Silicom](http://www.silicom-usa.com/) for their sponsorship in the form of discounted network cards for `chur` and to [Netgate](http://www.netgate.com/) for giving us `jura`. Thanks gang!