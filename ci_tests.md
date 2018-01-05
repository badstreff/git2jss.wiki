Because this is mostly built to run as CI, the base script does not do any validation, and nor are there plans todo so at this time.

Currently there are two validation tests written.

[Validate Files and folders](https://github.com/BadStreff/git2jss/blob/master/ci_tests/validate_files_and_folders.sh)
This script validates that there the files exist and a xml template exists

[https://github.com/BadStreff/git2jss/blob/master/ci_tests/validatexml.sh](https://github.com/BadStreff/git2jss/blob/master/ci_tests/validatexml.sh)
Validates the xml in the folders, this depends on xmllint being installed on your ci box.