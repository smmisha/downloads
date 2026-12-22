# Downloads

Ready builds of my free Windows programs whose source code is closed. One place for all of them: a program gets releases here, not a repository of its own. There is no source code here.

| Program | What it does | Latest version | Page |
| --- | --- | --- | --- |
| **Remo-n-te Desk** | Reach your own computer from another computer or a phone. This is the full version; the one in the Microsoft Store has no administrator features | [1.3.1](https://github.com/smmisha/downloads/releases/tag/remonte-desk-v1.3.1), 2026-12-22 | [English](https://socialmediamisha.vercel.app/remonte-desk.html) · [Русский](https://socialmediamisha.vercel.app/ru/remonte-desk.html) · [Українська](https://socialmediamisha.vercel.app/uk/remonte-desk.html) |

Programs with open source keep their downloads next to the code: [myDelo](https://github.com/smmisha/Delo/releases), [iReSign](https://github.com/smmisha/iReSign/releases). Everything I have in the [Microsoft Store](https://apps.microsoft.com/search/publisher?name=socialmediamisha).

## How it is organised

- One release per version of a program. The tag is the program and the version: `remonte-desk-v1.3.1`.
- A release holds the program and a `.sha256` file with its checksum. Older versions stay in the list.
- The table above always shows the newest version of each program. The "Latest" mark of GitHub is one for the whole repository, so do not rely on it.

## Check a download

```powershell
Get-FileHash .\Remo-n-te-Desk-1.3.1-win-x64.zip -Algorithm SHA256
```

The result must match the `.sha256` file and the program page.

## Support

studymishaforever@aol.com, or the [support page](https://socialmediamisha.vercel.app/support.html).
