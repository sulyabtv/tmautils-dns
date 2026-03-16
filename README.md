# tmautils-dns
DNS utilities for Internet measurement research. Part of the [tmautils](https://github.com/sulyabtv/tmautils) package family.

Installation:
```bash
pip install tmautils-dns
```

## API

| Utility / Function | What it does |
| --- | --- |
| `AsyncDnsPythonUtil` | Async DNS resolution (wraps `dnspython`) |
| `CzdsDownloadUtil` | Download ICANN CZDS zone files |
| `OpenIntelZoneStreamUtil` | Subscribe to OpenINTEL ZoneStream |
| `dns_msg_semantic_hash()` | Compute semantic hash of DNS messages |

## License
This project is licensed under [MPL-2.0](LICENSE) (Mozilla Public License 2.0).

What this means in practice:
- If you modify an existing file, your modifications must remain MPL-2.0.
- You can license new files however you want. (But I won't merge them unless they are MPL-2.0.)
- You can use this code alongside code under other licenses.

## Contributing
Contributions are highly welcome! See the [tmautils README](https://github.com/sulyabtv/tmautils/blob/main/README.md) for philosophy and design choices.

AI Policy: I don't consider AI tool usage any different from IDE usage. This also means that *you* are responsible for the code you write and *you* should inspect every line of code written by an LLM.
