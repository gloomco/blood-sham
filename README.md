# sham

Realistic fake data for tests, demos and sample databases, written in [Blood](https://blood-lang.org/).

```blood
let t = sham.seeded(42)

let p = sham.person(mut t)
p.first_name    // "Emma"
p.email         // "emma.lopez262@example.com"
```

Blood is pre-alpha and changes between releases. This version is tested with Blood 0.0.25.

## Install

```sh
blood pkg add github:griggsjared/blood-sham --branch main --name sham --test
```

Leave out `--test` to use it outside tests.

## What it makes

| Kind | Functions |
|---|---|
| People | `person`, `numbered_person`, `name`, `first_name`, `last_name`, `username`, `email`, `phone` |
| Places | `address` |
| Companies | `company`, `company_name`, `job_title` |
| Products | `product` |
| Dates | `date_between` |
| Web | `url`, `ipv4`, `uuid` |
| Text | `word`, `title`, `sentence`, `paragraph` |
| Your own lists | `one_of`, `one_of_weighted` |
| Names that break things | `awkward_name`, such as `Al O'Brien` or `山田 太郎` |

The parts of a record agree: a person's email comes from their name, a company's website and email
come from its name, and a ZIP code belongs to its city. Emails and websites use domains reserved for
examples, and phone numbers use a block reserved for fiction.

For a price, draw whole cents with `t.uint_span(499, 9999)`.

## Filling a table

Where usernames or emails must be unique, give each person a different row number:

```blood
let t = sham.seeded(42)
for row in 1..101u64 {
    let p = sham.numbered_person(mut t, row)
    insert(p.username, p.email)    // row 1: "emma.lopez1", "emma.lopez1@example.com"
}
```

Do not add values from `person`, `username` or `email` to the same unique column, as they can clash.

## In tests

Pass a test's own `std.Tape` instead of a seed. Blood then tries many people, and shrinks a failure
to simpler data:

```blood
test "every name fits on a badge" (seed: u64, mut t: std.Tape) {
    let p = sham.person(mut t)
    assert badge(p.first_name, p.last_name).len() < 20
}
```

If only a long last name breaks this, the failure is reported for `Al Featherstonehaugh`.

## Limits

- Values can repeat, emails included. For unique usernames and emails, see
  [Filling a table](#filling-a-table).
- Addresses and phone numbers are for the United States only.
- Do not use it for passwords or keys.

## License

[MIT](LICENSE)
