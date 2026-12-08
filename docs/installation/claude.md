# Claude Code

## Installation

Register the marketplace:

```bash
claude plugin marketplace add tavercot/gbf-catalog
```

Verify the marketplace registration:

```bash
claude plugin marketplace list
```

Start Claude Code:

```bash
claude
```

Run `/plugin`, select **gbf-catalog**, and install the desired plugin (e.g., `essentials`).

## Updating

Refresh the marketplace:

```bash
claude plugin marketplace update gbf-catalog
```

Update the desired plugin (e.g., `essentials`):

```bash
claude plugin update essentials@gbf-catalog
```

## References

- [Claude Code plugin documentation](https://code.claude.com/docs/en/plugins)
