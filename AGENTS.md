This is a Blood package. Blood changes between releases, so check `blood guide` (`blood guide std`, `blood guide list`) instead of guessing at syntax.

After an edit, run `blood check`, `blood lint` and `blood test`.

- Easy to maintain and use comes before more features. Offer one obvious way to do each thing.
- One topic per file, with its word lists and tests beside it.
- Every function that makes data takes `mut t: std.Tape` first and draws only from it, so a seed always repeats.
- After a release, changing a list, or the order or number of draws, changes everyone's seeded data. Say so in the release notes.
- Put the simplest entry first in each list, because failing tests shrink towards it.
- Nothing may reach a real person: use only reserved domains, phone numbers and IP addresses.
- `caps` stays empty, so users have nothing to approve.
- To change the supported Blood version, update `README.md` and `.github/workflows/ci.yml`.
