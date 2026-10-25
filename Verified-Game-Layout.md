# Verified game layout

This supersedes the original exploratory 48-byte actor interpretation. All actor-relative offsets below are **zero-based**. VGA is the only supported mode.

## Executable compatibility

The following SHA-256 hashes identify the actual `SPIDEY.EXE` files, not their containing folders or download archives.

| Version | Size (bytes) | SPIDEY.EXE SHA-256 | SpideyNet status |
|---|---:|---|---|
| Working build | 231936 | `0695C840053C920BF198FA203AE64F8A028AA28EA186351AFA0AD4DE9EFD93F0` | Supported, verified build |
| Alternate build | 40511 | `14D09A7E8159445A405DA8CE3AB7D232A72EFE9849264646D83DCCA361AE2515` | **Currently unsupported**; reported not to work with the client |

The alternate executable requires further investigation before support can be added. Its smaller file size alone does not establish the reason for incompatibility. Folder names are only labels for the tested files; use the hash to identify your version.

To check your executable on Windows:

```powershell
Get-FileHash -LiteralPath 'C:\path\to\SPIDEY.EXE' -Algorithm SHA256
```

## Native memory layout

Live verification used DOSBox 0.74-3 with the normal CPU core. The offsets are specific to the researched game build; other builds are unverified. DS/CS offsets are emulated segment-relative addresses, not absolute Windows process addresses.

| Field | DS address / actor-relative offset |
|---|---|
| Native actor count | DS:`0x928B`, unsigned 16-bit word |
| Local player record | DS:`0x92B1`, immediately after `Mary Jane is DEAD!` |
| Actor stride | `0x32` = **50 bytes** |
| Input | actor +1 |
| X | actor +2, signed 16-bit little-endian |
| Y / facing / rendered pose | actor +4 / +5 / +6 |
| Animation-script pointer | actor +19; **not** the rendered sprite frame |
| Descriptor pointer | actor +31, 16-bit |
| Collision bounds | actor +33 through +38 |
| Health | actor +39; `0xC0` = 192 = full health |
| Previous X / Y / facing | actor +44 / +46 / +47 |
| Attack fields | actor +48 / +49 |

The apparent two-byte enemy header in the old notes is the preceding actor's final two bytes. Descriptor bytes are pointers: zeroing them or sharing an active local descriptor can corrupt native behavior. SpideyNet constructs guests with separate inactive descriptors and local graphics references.

Player poses occupy `0x00..0x1F`. Facing uses three renderer bits: axis swap, horizontal flip and vertical flip. Value 4 is a ceiling pose. Y wraps near the top: raw 250 represents -6; ordinary coordinates 128..175 remain positive. Casting every Y byte to a signed byte is incorrect.

Guest slots are actor indexes **5–11**; indexes **12–16** hold private descriptor storage. Rendering extends the drawing range while physics and room scripts retain their native count. Colour mode hides native guests and composites their sprites into the backing buffer.

Native web endpoints are DS:`0x9658`/`0x965A`; origins are DS:`0x965C`/`0x965E`. Actor +17 bit 1 also changes animation-script parsing. It is not an independent display toggle and must not be forced to create a web. The game owns shot lifetime.

For instruction listings, tile maps, moving objects and frame-boundary implementation, see [RESEARCH.md](https://github.com/aprofessionalpirate/nsasmo/blob/master/SpideyNet/RESEARCH.md) and the [Game bridge source](https://github.com/aprofessionalpirate/nsasmo/tree/master/SpideyNet/Game).
