# Known Issues

## Skydive access is restricted in the EEA, United Kingdom, and Switzerland

OpenAI limits Skydive availability by plan and region. Freefall connects to OpenAI's Skydive service directly, so the restriction is enforced by the service and affects every client, including the sandbox mode.

### Availability rules

According to OpenAI's [Using Skydive on Mac and Windows](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) help article:

- **ChatGPT Plus** (holiday promotion): Skydive is available outside the European Economic Area (EEA), the United Kingdom, and Switzerland.
- **ChatGPT Pro 100, Pro 200, and Pro 500**: Skydive is included except in the EEA, the United Kingdom, and Switzerland.
- **ChatGPT Business Premium seat**: Skydive is available anywhere ChatGPT is available, including the EEA, the United Kingdom, and Switzerland.
- **ChatGPT Business Standard seat**: Skydive can be tried anywhere ChatGPT Business is available.

### Symptoms

- `freefall --probe` may report valid authentication, usage data, and `tbo/primary: available=true` for an account that cannot start a session. The `tbo/primary` result does not reflect the Skydive regional gate.
- Starting a session, including `--mode sandbox`, fails before WebRTC media negotiation with:

  ```text
  freefall: Skydive offer failed (HTTP 403 Forbidden)
  ```

- A direct `POST https://chatgpt.com/realtime/sd` with the same account returns HTTP 403 with a generic `invalid_request_error` / `forbidden` response.

### Diagnosis

The rejection happens at Skydive signaling (`POST https://chatgpt.com/realtime/sd`). Changing the user agent, `oai-client-version`, or product SKU headers does not clear the 403 when the account or region is ineligible. This was observed with Freefall 0.13.3 from Germany on a ChatGPT Plus account on 2026-12-20.

### Options

- Use an eligible plan or seat (for example, a ChatGPT Business Premium seat) or an account in a supported region.
- Check the current plan and regional rules in the [official help article](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac).
- Offline Freefall features such as `--demo`, `--print-context`, and local overlay tests continue to work without Skydive access.
