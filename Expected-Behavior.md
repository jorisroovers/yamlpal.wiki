We use this page to describe expected yamlpal behavior for commands that haven't been implemented yet

# find
```bash
# find should take a format string
$ yamlpal find --format "%line %value %key" "bill-to/address/city"
11: city : Royal Oak

$ yamlpal find --format "%line:%literal" "bill-to/address/city"
11:        city    : Royal Oak

# Default format: "%key: value"
$ yamlpal find "bill-to/address/city"
city    : Royal Oak

# format: "%literal"
$ yamlpal find --literal "bill-to/address/city"
        city    : Royal Oak

# format: "%line"
$ yamlpal find --line "bill-to/address/city"
11

# format: "%value"
$ yamlpal find --value "bill-to/address/city"
Royal Oak

# finding blocks should also be possible, but this can be an improvement
$ yamlpal find "bill-to/address"
address:
    lines: |
        458 Walkman Dr.
        Suite #292
    city    : Royal Oak
    state   : MI
    postal  : 48046
```



