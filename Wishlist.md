- Check that input file is a valid yaml file
- Code cleanup
- ~~Read file names from standard input~~
- ~~File input using @ syntax: inject multiple lines at once~~
- Better examples/docs
- ~~Inline file editing~~
- **PyPi package**
- New line should be assumed on insertion
- Subcommands ([expected behavior](/jorisroovers/yamlpal/wiki/Expected-Behavior))
  - ~~insert: insert new line(s) into file~~
  - delete: delete an existing line from the file
  - replace: replace an existing line from the file
  - find: find a line in a file
     - support for finding in multiple files (similar to insert's support for multiple files)
  - check: check that line matches a given regex

- Support for working with lines that contain references (e.g.:  ship-to: *id001 in examples/sample1.yml).
- Support for working with blocks (e.g. matching bill-to/address without further specification)

