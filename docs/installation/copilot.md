# GitHub Copilot

## Installation

Register the marketplace:

```bash
copilot plugin marketplace add tavercot/gbf-catalog
```

Verify the marketplace registration:

```bash
copilot plugin marketplace list
```

Start Copilot:

```bash
copilot
```

Run `/plugin`, open the Marketplace view, select **gbf-catalog**, and install the desired plugin (e.g., `essentials`).

## Updating

Refresh the marketplace:

```bash
copilot plugin marketplace update gbf-catalog
```

Update the desired plugin (e.g., `essentials`):

```bash
copilot plugin update essentials
```

## References

- [GitHub Copilot CLI plugin documentation](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)
