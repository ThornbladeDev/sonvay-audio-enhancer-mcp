# Sonvay Audio Enhancer — MCP server

Fix quiet movie audio. The audio finishing tool for AI movies: free loudness diagnosis, then one call fixes quiet dialogue and clipping peaks to Theatre Quality.

AI-generated video almost always ships with broken audio: dialogue buried far below platform target, peaks that clip on phone speakers, inconsistent loudness between scenes. Sonvay Audio Enhancer is the finishing step an agent or workflow calls after generating a clip and before publishing it.

## Tools

### `sonvay_analyse_audio_loudness` (free, read-only)
Use this when a user or workflow has an audio or video file and needs to know whether it is too quiet, too loud, clipping, or ready to publish. Measures integrated loudness (LUFS), true peak, dialogue level and silence, and returns a pass/warn/fail verdict against YouTube, podcast, streaming or cinema targets with the exact faults and timestamps. Free, read-only, does not modify the file. Do not use to generate audio, transcribe speech, or edit video picture. Phase 0 accepts WAV audio up to 120 seconds via public HTTPS `input_url`, `upload_id`, or small base64 WAV.

### `sonvay_enhance_audio_theatre_quality` (paid, US$0.05/min, 10 free test minutes)
Use this when analysed audio is too quiet, dialogue is hard to hear, peaks are unsafe, or an AI-generated video/podcast needs cinema-style finishing before delivery. Applies dialogue clarity EQ, levelling, compression and loudness normalisation to the chosen target and returns a new enhanced file plus a before/after QC report. Quoted before charging, charged only on success, original file unchanged. Do not use for music mastering, transcription, or generating new audio. Phase 0 accepts WAV audio up to 120 seconds and returns WAV.

## Connect

Remote MCP server (Streamable HTTP): `https://sonvay.com/mcp`

Claude Code:

```bash
claude mcp add --transport http sonvay-audio-enhancer https://sonvay.com/mcp
```

Generic MCP client config:

```json
{
  "mcpServers": {
    "sonvay-audio-enhancer": {
      "type": "http",
      "url": "https://sonvay.com/mcp"
    }
  }
}
```

## REST / OpenAPI

- Docs and pricing: https://sonvay.com/theatre-quality-api/
- OpenAPI: https://sonvay.com/openapi.json
- Agent card: https://sonvay.com/.well-known/agent-card.json
- llms.txt: https://sonvay.com/llms.txt

## Pricing

Free analyse. Enhance is US$0.05 per audio minute with 10 free test minutes, charged only on success.

## Support

Sonvay is an Australian audio tools company. Support: https://sonvay.com/support

## Licence

MIT for this listing/wrapper repository. The hosted Sonvay service itself is proprietary.
