# OpenZeppelin's Process for ERC Implementation

ERC standards must be **merged** as `draft` or `final` to be included in OpenZeppelin. You can see a list of existing `draft` and `final` ERCs on [https://eips.ethereum.org/erc](https://eips.ethereum.org/erc).

Once a standard has been merged as draft, [most discussion on the standard has taken place](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1.md). The standard can still be altered at any time before it is made `final`, which means that is still a proposal and subject to change. At this point, though, it's beneficial for the community to use a canonical, collectively-audited implementation and identify any shortcomings in the standard.

When contributing a `draft` ERC implementation, place it within the `//contracts/proposals/ERC###` folder. This enforces that users of the contract are aware of its `draft` status and ability to change before it is `final`.

Once an ERC has been marked as `final` (or is being contributed as `final` in the first place), the contract must be placed in the most logical location (i.e., token standards go in `//contracts/token/ERC###`, etc).

---

Note that a variety of ERCs not merged as `draft` or `final` are currently included in OpenZeppelin without the `proposal` folder prefix; these implementations were merged before the process above was defined.