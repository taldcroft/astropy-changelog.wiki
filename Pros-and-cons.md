This wiki is for listing pros and cons of this concept (called `astropy-changelog` in this document) for managing the astropy changelog relative to other options, which include:

- Current status quo
- [Towncrier](https://github.com/hawkowl/towncrier). Used by Numpy (since [recently](https://github.com/numpy/numpy/pull/13908)).
- [blurb](https://pypi.org/project/blurb/). Used by CPython.
- [reno](https://docs.openstack.org/reno/latest/). From OpenStack.
- [Others?]

## Pros for astropy-changelog

- Basic proof of concept (POC) implementation is done.  Some process details need work, but similar process details would need work in other other new implementation (e.g. towncrier).
- Easier for contributors to add a new change entry (compared to current system).  (I always find it difficult to find the right place in the file.)  
- Easier for PR reviewers to check (compared to current).
- Easier for astropy release manager (I think!).
- Puts all astropy change information (including legacy) into a well-defined data structure that can be easily manipulated, searched, filtered, and reformatted into multiple output target formats.  Towncrier does not have this capability.
- Supports multiple release versions, astropy subpackages, change types (Bug, New Feature, API change, Performance, etc), and PR numbers for each change.  Towncrier does not support this.
- Potential for output formats beyond CHANGES.rst, e.g. an auto-updated web page with all changes.
- Potential for making the changes RST files be version tagged, e.g. CHANGES-4.0.0.rst, CHANGES-3.2.2.rst, etc.

## Cons

- New and different, requires contributors to learn a new system.
- Process for avoiding merge conflicts (adding entry to a pseudo-random place in the file chosen by PR developer) is a little hacky, but likely to succeed *most* of the time.
- The YAML itself is not human-friendly (since it is not ordered) and requires other tools and process to make it easy to see changes.
- Does not re-use tools in the wider ecosystem, excluding potential sources of support
- Requires us to maintain this changelog tool