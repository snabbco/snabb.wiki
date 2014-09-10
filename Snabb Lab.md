Servers devoted to the Snabb Switch project and usable by all known developers.

Want to be a known developer? Sure! Just edit [authorized_keys](https://github.com/SnabbCo/snabbswitch/blob/master/authorized_keys) and send a pull request. No fuss.

## Guidelines

- Feel at home. These servers are here for you to play with and enjoy.
- Check with the mailing list before making global changes. (Not everybody wants your ultimate zsh config!)
- Don't keep precious data on the servers. We might want to reinstall them at short notice.

### chur.snabb.co
[<img src="http://snabb.co/misc/chur.jpg" align="right">](http://snabb.co/misc/chur-large.jpg)
Performance testing server. Supermicro, dual Xeon-E5, 20 x 10GbE (Intel 82599ES).

To create your own account:

    ssh -p 2020 root@lab1.snabb.co  # Login to chur
    useradd -G sudo -m myusername   # Create account
    su - myusername                 # and now you are in business

The machine has 10 Intel 82599-based NICs each with a pair of cross-connected 10G ports. See all available ports with `lspci | grep 10-Gigabit`.

### arbon.snabb.co & bern.snabb.co

Hetzner EX6 servers. Scheduled to be decommissioned.

We are grateful to [Silicom](http://www.silicom-usa.com/) for their sponsorship in the form of discounted network cards for this server. Thanks guys!
