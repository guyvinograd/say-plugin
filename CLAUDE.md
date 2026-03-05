# say-plugin

This plugin provides a `say` skill that speaks text aloud through Windows speakers using built-in TTS.

## Skills

### say

Trigger when the user asks to say something out loud (e.g. "say hello", "say all done", "say task complete").

Speak the message using PowerShell:

```bash
powershell -c "Add-Type -AssemblyName System.Speech; (New-Object System.Speech.Synthesis.SpeechSynthesizer).Speak('message here')"
```

Replace `message here` with the text to speak.

- Windows only (requires `System.Speech` assembly)
- No external dependencies
