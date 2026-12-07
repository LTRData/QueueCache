# QueueCache agent instructions

Read [README.md](README.md) and [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md). This repository preserves the original proof of concept; development was taken over in another developer's fork. Do not treat this repository as the actively maintained implementation or begin a modernization without maintainer agreement.

This experimental kernel storage filter can lose acknowledged writes and corrupt filesystems. Never install it on production systems or use valuable disks to test it. Preserve warnings, original attribution and the MIT/MS-LPL file-specific licensing described in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Do not weaken durability requirements or claim runtime validation from source review.
