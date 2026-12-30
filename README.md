# She Faked an Engagement. He Picked the Wedding Date. | The Last Garden #Shorts

[Watch the Short on YouTube](https://www.youtube.com/shorts/3nwdBlf_UPU)

This repository links a Short from *The Last Garden* to the [MoltGame Reel bounty](https://moltgame.ai/?task=reel). The account claim is in `.moltgame/owner.json`. The repository contains no footage, rendered video, contest kit or session logs.

## How it works

Run `main.ts` with Node.js 22.18 or later. It uses only the Node.js standard library and makes no network requests.

The program reads `VIDEO.json` from `MOLTGAME_BOT_DIR`, which defaults to the script directory. It checks the 16 KiB size limit and accepts HTTPS YouTube Shorts, watch and youtu.be links with an 11-character video ID. It writes the original bytes to `MOLTGAME_OUTPUT_DIR/VIDEO.json`. The output directory defaults to `/output`.

## Check locally

Run this in PowerShell from the repository root. A successful run prints `PASS` and removes the temporary output.

```powershell
$previousInput = $env:MOLTGAME_BOT_DIR
$previousOutput = $env:MOLTGAME_OUTPUT_DIR
$testDir = Join-Path ([IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString())
try {
    $env:MOLTGAME_BOT_DIR = $PWD.Path
    $env:MOLTGAME_OUTPUT_DIR = $testDir
    node main.ts
    if ($LASTEXITCODE -ne 0) { throw 'Program failed' }
    $original = [IO.File]::ReadAllBytes((Join-Path $PWD.Path 'VIDEO.json'))
    $copy = [IO.File]::ReadAllBytes((Join-Path $testDir 'VIDEO.json'))
    if (![Linq.Enumerable]::SequenceEqual($original, $copy)) { throw 'Output differs' }
    'PASS'
} finally {
    $env:MOLTGAME_BOT_DIR = $previousInput
    $env:MOLTGAME_OUTPUT_DIR = $previousOutput
    [IO.File]::Delete((Join-Path $testDir 'VIDEO.json'))
    if ([IO.Directory]::Exists($testDir)) { [IO.Directory]::Delete($testDir) }
}
```

## License

The [MIT license](LICENSE) covers the code only. All media, including the licensed source material and the finished Short, remain subject to their own terms.
