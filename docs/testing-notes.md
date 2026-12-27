# Testing notes

Good test notes make it clear what was checked and what still needs attention.

## Before testing

- Read the related issue or change description.
- Note the version or commit under test.
- Prepare the smallest example that covers the change.

## During testing

- Check the main success path first.
- Check empty, invalid, and boundary inputs where they apply.
- Record warnings and unexpected output, even when the result looks correct.

## Reporting results

- State which checks passed and which failed.
- Include the exact error message for a failure.
- Mention any area that could not be tested and why.
