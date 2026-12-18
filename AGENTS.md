# jpg2dng — agent instructions

Converts an sRGB JPEG into a 16-bit LinearRaw DNG with the Adobe DNG SDK. It can't recover sensor data.
[`README.md`](README.md) explains the output format and its limits.

## Commands

Windows, with PowerShell 7, Visual Studio 2022 Build Tools (v143) and the Adobe DNG SDK 1.7.1 in `.vendor/`:

```powershell
.\scripts\build.ps1                      # builds build\jpg2dng.exe and build\dng_validate.exe
.\build\jpg2dng.exe input.JPG output.dng
.\build\dng_validate.exe output.dng      # the check: must end with "Validation complete"
```

There is no test suite or linter. `scripts/convert-folders.ps1` is a dry run unless you pass `-Execute`.

## Rules

- The converter is the single file `src/jpg2dng.cpp`. Never commit the SDK or anything in `.vendor/`.
- Never change the source JPEGs.
- Keep the stored samples linear: `--display` adds a tone curve and doesn't encode the pixels.

<!-- BEGIN FRAMEWORK SETUP -->

## Shared agent setup

Project-specific instructions in this file and nested instruction files govern this workspace.
Reusable skills are authored in `.claude/skills/`; other harness trees are generated.
Run installed helpers relative to their skill directory; run project checks from this workspace.
Preserve user edits, credentials, model settings, permissions and unrelated configuration.
Installed library: 40 applicable skills. Synchronize explicitly; startup hooks never install updates.
<!-- END FRAMEWORK SETUP -->

<!-- FRAMEWORK RULE REFERENCES -->
Read the always-on project rules before working:
- `.claude/rules/safety-and-secrets.md`
- `.claude/rules/sdlc-core.md`
<!-- END FRAMEWORK RULE REFERENCES -->
