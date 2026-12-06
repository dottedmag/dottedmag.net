title: P-256 and the cost of compatibility
date: 2026-12-06
----

On 2 December 2026, the NSA urged an accelerated transition to post-quantum cryptography. Next day Google [announced](https://blog.google/security/keeping-https-connections-safe-in-chrome/) that Chrome will stop trusting certificate authorities using P-256 keys on 15 March 2027. 

[Filippo Valsorda's reading of the NSA advisory](https://words.filippo.io/nsa-advisory/) is that 256-bit elliptic curves, including P-256 and Curve25519, are either broken or substantially weaker than previously thought. Bruce Schneier [subsequently reported](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) hearing from a reliable source that P-256 had been broken.

There is an interesting systems engineering problem here, irrespective of the details of the cryptanalytic breakthrough.

## Why P-256?

NIST standardized several elliptic curves with different security margins:

| Curve | Classical security strength |
|---|---:|
| P-256 | 128 bits |
| P-384 | 192 bits |
| P-521 | 256 bits |

The difference in computational cost between P-256 and P-521 is several-fold, depending on hardware and implementation. The difference in estimated cost of a generic attack is a factor of 2<sup>128</sup>.

Who cares about the computational cost of elliptic curve cryptography?

If you are operating a CDN handling billions of TLS connections, a several-fold difference in the cost of ECDH translates into a non-trivial number of servers, power consumption, cooling, and ultimately money.

If you are establishing an SSH connection to your server or opening a page in your browser, the difference amounts to a fraction of a millisecond.

There are other legitimate reasons to prefer P-256: embedded devices with slow CPUs, limited memory and power budgets, and, of course, 128 bits of security was considered plenty. The interesting question is not why some participants of the system preferred P-256, but why almost everyone ended up using 256-bit curves.

## Compatibility

Cryptographic protocols involve at least two parties. Choosing a cryptographic algorithm is not something one party can do independently.

TLS 1.3, standardized in 2018, requires implementations to support P-256. Support for P-384 and P-521 is optional.

Imagine you are developing a piece of network-connected equipment and have to decide which elliptic curves to support:

- P-256 is guaranteed to be supported by compliant TLS implementations.
- Your MCU might have hardware acceleration for P-256, but not P-521.
- Your cryptographic library has a well-optimized implementation of P-256.
- Additional curve support requires more code, testing and certification.

Unless you have a specific requirement to support larger curves, why bother?

Now imagine thousands of hardware manufacturers and software developers making this decision.

Eventually, even if you are willing to spend more computational resources on cryptography, you cannot necessarily do so without losing interoperability.

The system converges on a common denominator. And [systems are sticky](https://dottedmag.net/blog/systems-are-sticky/).

## Migration

Cloudflare [announced](https://blog.cloudflare.com/project-quantum-leap/) that it intends to become fully post-quantum by the end of 2027.

Cloudflare has been working on post-quantum cryptography since at least 2017. According to the announcement, 73% of human connections to its network already use post-quantum encryption.

Cloudflare has cryptographers on staff, control over its software stack, extensive automated deployment infrastructure, and the engineering capacity to participate in the development of new cryptographic standards.

For Cloudflare, the recent developments mean accelerating an ongoing engineering project.

Now consider what migration looks like elsewhere:

- A small company needs to figure out which cryptographic algorithms are used throughout its software and equipment.
- A hospital needs to update equipment that was certified with a specific set of software and hardware.
- An industrial plant needs to update 5-years-old controllers that were expected to have a 30-year lifetime.
- A manufacturer needs to replace an MCU because it does not have enough memory or unable to compute signatures fast enough to fit into existing real-time budget.
- A user is foced to replace a perfectly working piece of equipment because its manufacturer went out of business.

Some of these problems can be solved by a library upgrade, some require changing hardware, some require scraping entire systems and replacing them.

And unlike Cloudflare, most of these participants haven't spent the last ten years preparing for this transition.

## The conflict

There are two interesting asymmetries here.

The participants of the system that benefited most from the computational efficiency of smaller curves are also among those best equipped to migrate away from them.

The participants that benefited least are often the least equipped to migrate.

A large infrastructure provider had a good economic reason to prefer P-256. A small organisation running a handful of servers had much less reason to prefer it, but plenty of reasons to conform to what the rest of the world was using.

Now both have to migrate, and the latter might not even have anybody on staff who understands what needs to be migrated.

The savings in computational resources were accumulated by individual companies over the years. The cost of the transition is going to be borne by the entirety of the society that depends on digital infrastructure, including people who had no say in the original engineering decision.

Note that this does not require any collusion or malice on the part of large technology companies. It is a consequence of participants of a system optimizing for their own objectives, and of the system having no mechanism to adequately account for the conflict between these objectives.

## What could have been done differently?

Would ubiquitous adoption of P-521 have prevented the current situation? We don't know. The details of the attack are not public, and in any case sufficiently powerful quantum computers render all three curves insecure.

However, making support for larger curves ubiquitous would have allowed participants to make their own decisions about the trade-off between computational cost and security margin.

There is also a question of why the same trade-off was appropriate for an ephemeral TLS key, a certificate authority key, and a key embedded into the boot ROM of a device expected to operate for thirty years.

The computational cost of verifying a firmware signature once per boot is hardly comparable to the computational cost of establishing millions of TLS connections per second. The cost of replacing the corresponding cryptographic algorithms is hardly comparable either.

Saving CPU cycles is an optimization. Having the rest of humanity pay for the consequences of saving those CPU cycles is a rather different proposition.

<hr>

*[Comments here](https://news.ycombinator.com/item?id=50783069)*
