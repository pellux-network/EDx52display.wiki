# Configuration

EDx52display uses a `conf.yaml` file in the installation folder to configure its behavior.

## Example `conf.yaml`

```yaml
journalsfolder: "%USERPROFILE%\\Saved Games\\Frontier Developments\\Elite Dangerous"

pages:
  destination: true
  location: true
  cargo: true
```

### Options

- **journalsfolder**: Path to your Elite Dangerous journal files. Supports environment variables like `%USERPROFILE%`.
- **pages**: Enable or disable pages by setting them to `true` or `false`.
  - `destination`: Show the Destination/FSD Target page.
  - `location`: Show the Current Location/Planet page.
  - `cargo`: Show the Cargo page.

> If you disable a page, it will not appear on the MFD.

## Command Line Arguments

- `--log`: Set the desired log level. Options:
  - panic
  - fatal
  - error
  - warning
  - info (default)
  - debug
  - trace

---
