> [Manuals](_index.md) · Discover · **Public alpha** · [Français](../UNIVERSAL_COMPATIBILITY_ARCHITECTURE.md)

# Compatibility with other systems

For OrbitOne OS 1.3.0-alpha.1, evaluate data transfer, network access and program execution separately. Reading the same document on two systems does not establish application compatibility.

| Use case | Evaluation scope | Limits |
| --- | --- | --- |
| Linux x86-64 programs | Two Ring 3 test programs produced the expected output and exit codes. | The dynamic test uses a synthetic interpreter. Everyday applications and Ubuntu packages remain unverified. |
| Windows, macOS and HarmonyOS programs | General execution remains unverified. | Keep your original applications and recovery media. |
| Documents | Glass exports DOCX, XLSX, PPTX and PDF copies. Sample files have been read on macOS. | XLSX formulas remain text. Check tables, layout and slides on the receiving computer. |
| Mail | OMail prepares local drafts and ICS calendar events. | Remote exchanges were simulated on the host. Glass does not synchronize accounts. |
| Local network | Test each service using another device on a private segment. | SSH diagnostics stop after identification. Remote shell and SFTP are unavailable. |

See the [results and limits](QUALIFICATION_ORBITONE.md), [office guide](ORBIT_WORKSPACE.md), [Ubuntu trials](UBUNTU_MIGRATION_GUIDE.md) and [Windows client tests](WINDOWS_CLIENT_TESTING_GUIDE.md).
