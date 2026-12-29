# sham

Realistic fake data for tests, demos and sample databases, written in [Blood](https://blood-lang.org/).

```blood
let t = sham.seeded(42)

let p = sham.person(mut t)
p.first_name    // "Eli"
p.email         // "eli.usman262@example.com"
```

Blood is pre-alpha and changes between releases. This version is tested with Blood 0.0.26.

## Install

```sh
# The newest version:
blood pkg add github:griggsjared/blood-sham --branch main --name sham --test

# Or one release:
blood pkg add github:griggsjared/blood-sham@v0.1.0 --name sham --test
```

Leave out `--test` to use it outside tests.

## What it makes

| Kind | Functions |
|---|---|
| People | `person`, `numbered_person`, `name`, `first_name`, `last_name`, `username`, `email`, `phone` |
| Places | `address` |
| Companies | `company`, `company_name`, `job_title` |
| Products | `product` |
| Dates and times | `date_between`, `time_between` |
| Web | `url`, `ipv4`, `uuid` |
| Text | `word`, `title`, `sentence`, `paragraph` |
| Your own lists | `one_of`, `one_of_weighted`, `some_of`, `shuffled` |
| Yes or no | `chance` |
| Names that break things | `awkward_name`, such as `Al O'Brien` or `山田 太郎` |

The parts of a record agree: a person's email comes from their name, a company's website and email
come from its name, and a ZIP code belongs to its city. Nothing reaches a real person: emails and
websites use domains reserved for examples, phone numbers use a block reserved for fiction, and IP
addresses use ranges reserved for documentation.

For a price, draw whole cents with `t.uint_span(499, 9999)`.

## Filling a table

Where usernames or emails must be unique, give each person a different row number:

```blood
let t = sham.seeded(42)
for row in 1..101u64 {
    let p = sham.numbered_person(mut t, row)
    insert(p.username, p.email)    // row 1: "eli.usman1", "eli.usman1@example.com"
}
```

Do not add values from `person`, `username` or `email` to the same unique column, as they can clash.

`blood run people.main -- 42` prints ten people as CSV, using the program in
[`examples/people`](examples/people/main.blood).

## In tests

Pass a test's own `std.Tape` instead of a seed. Blood then tries several people, and shrinks a
failure to simpler data:

```blood
test "every name fits on a badge" (seed: u64, mut t: std.Tape) {
    let p = sham.person(mut t)
    assert badge(p.first_name, p.last_name).len() < 20
}
```

Blood tries eight people unless you ask for more. `blood test --seeds 1000` finds a name that is too
long, and shrinks it to `Al Featherstonehaugh`.

## Limits

- Values can repeat, emails included. For unique usernames and emails, see
  [Filling a table](#filling-a-table).
- Addresses and phone numbers are for the United States only.
- Do not use it for passwords or keys.

## License

[MIT](LICENSE)
