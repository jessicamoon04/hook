# Hook Check

**A phishing and scam checker that reads your private messages on your own device.**

Live: https://hook-neon-nu.vercel.app

Paste a suspicious link, email or text message. Hook Check inspects every link in it (fake brand names, look-alike spellings, brand-new domains, where short links really lead) and then gives a plain-English **second read of the message itself** using Firebase AI Logic hybrid inference:

- **On your device** with Gemini Nano in Chrome when the model is available. The message never leaves the device.
- **In the cloud** with Gemini, only after the person clicks to allow it, when the device can't run the model or the message is too long for it.

## Why hybrid inference matters here

The messages people most need checked are the most private ones: bank alerts, OTP requests, "Hi mum, new number" texts from someone pretending to be family. Asking people to upload those to a server to find out whether they are a scam is a bad trade, especially on the free tier of a cloud API, where the provider may use what's sent to improve its products.

So the hybrid split in Hook Check is a privacy decision, not only a speed one:

| Situation | What happens |
|---|---|
| Gemini Nano is downloaded in Chrome | The message is read on the device automatically. Badge: *Read on your device by Gemini Nano, nothing sent*. |
| Chrome can download Gemini Nano | The visitor is offered a one-click download (with progress), or the cloud instead. |
| Browser can't run an on-device model (Safari, Firefox, most phones) | The visitor is told why and asked before anything is sent. The hybrid SDK then falls back to the cloud. |
| Message is longer than the on-device limit | The visitor is asked before it goes to the cloud model. |

Every result shows where it was produced, using the SDK's `inferenceSource`.

The audience is everyday people, starting with Nigeria, where bank-impersonation (BVN/NIN "verification"), fake payment alerts and family-emergency scams are common. Hook Check already recognises Nigerian bank domains (GTBank, UBA, First Bank, OPay) and the AI prompt is written for those scam patterns.

## How Firebase AI Logic is used

All AI code is in [`src/ai.js`](src/ai.js), bundled into `assets/hook-ai.js` and loaded by `index.html`.

```js
const ai = getAI(app, { backend: new GoogleAIBackend() });

// On-device first, cloud fallback, one model object
hybridModel = getGenerativeModel(ai, {
  mode: InferenceMode.PREFER_ON_DEVICE,
  onDeviceParams: { createOptions: LOCAL_OPTIONS, promptOptions: { responseConstraint: SCHEMA } },
  inCloudParams: cloudParams // gemini model, responseJsonSchema: SCHEMA, thinking level
});

const result = await model.generateContent(buildPrompt(message, linkNotes));
result.response.inferenceSource; // "on_device" | "in_cloud", shown to the user
```

- **One JSON Schema for both models.** Gemini Nano gets it as the Prompt API's `responseConstraint`, the cloud model as `responseJsonSchema`, so both return the same structured verdict (`scam` / `suspicious` / `looks_safe`, who is being impersonated, quoted red flags, next steps) and the page renders either the same way.
- **Consent before cloud.** Before calling the model the page checks `LanguageModel.availability()` with the same options the SDK uses. `PREFER_ON_DEVICE` only stays local when the model is `available`, so the page runs automatically only in that case and otherwise asks first. (We checked the SDK source: an on-device failure throws rather than silently falling back.)
- **Rule engine plus model.** The deterministic link checks run first; their findings are passed to the model as context so the two don't contradict each other. The model also covers messages with no links or keywords at all, which the rule engine alone had to reject.
- **Prompt-injection guard.** The pasted message is wrapped in delimiters and declared untrusted. The output is schema-constrained, clipped, validated and rendered with `textContent` only.

### Other Firebase products

- **App Check** (reCAPTCHA v3) protects the AI Logic endpoint. Enforcement is on. Local development uses an App Check debug token.
- **Remote Config** holds `ai_enabled` (kill switch), `cloud_model`, `cloud_thinking_level`, `max_on_device_chars` and `max_cloud_chars`, so the model and routing can be tuned without a redeploy. Thinking level matters: we measured about 83 s at the default, 24 s at `LOW`, and use `MINIMAL`.

## Project structure

```
index.html            The app (rule engine, UI, AI panel)
src/ai.js             Firebase AI Logic hybrid inference, App Check, Remote Config
src/firebase-config.js  Public Firebase web config and reCAPTCHA site key
assets/hook-ai.js     Built bundle of src/ (committed so the site needs no build step)
api/domain-age.js     Vercel function: domain registration date via RDAP
api/expand.js         Vercel function: where an allow-listed short link leads
vercel.json           Security headers (CSP allows only Firebase and reCAPTCHA hosts)
privacy.html, cookies.html, terms.html
```

## Run it yourself

Requirements: Node.js 18+, a Firebase project, Chrome for on-device inference.

1. **Firebase:** create a project, open **AI Logic**, choose the **Gemini Developer API**, and register a web app.
2. **App Check:** create a reCAPTCHA v3 key (add `localhost` and your domain), then register it in **App Check > Apps** with the secret key.
3. Put your web config and the reCAPTCHA **site** key in `src/firebase-config.js`.
4. Build:
   ```
   npm install
   npm run bundle
   ```
5. Serve the folder on `http://localhost` with any static server (for example `npx serve .`). Open the browser console, copy the **App Check debug token** it prints, and add it under **App Check > Apps > Manage debug tokens**.
6. **On-device model:** in Chrome, enable `chrome://flags/#prompt-api-for-gemini-nano` and `chrome://flags/#optimization-guide-on-device-model` (Enabled BypassPerfRequirement), relaunch, and check `chrome://on-device-internals`. Or use the **Download the on-device model** button in the app.
7. Optional: add the Remote Config parameters listed above to change behaviour without rebuilding.

The `/api` functions run on Vercel. Locally, age and short-link lookups simply show as unavailable.

## Built during #BuildHybridAI

Hook Check existed before the contest as a rule-based link checker (link analysis, domain age, short-link expansion, scam-wording patterns). During the submission period we added:

- Firebase AI Logic hybrid inference (`src/ai.js`): Gemini Nano on device, Gemini in the cloud, one shared schema
- the consent flow, in-page Gemini Nano download with progress, and on-device/cloud badges
- AI reads for messages with no links or scam keywords
- App Check with reCAPTCHA v3, Remote Config parameters, and a CSP updated for Firebase
- privacy, cookie and terms pages rewritten to describe the AI feature accurately, including the free-tier data terms

## License

Apache License 2.0. See [LICENSE](LICENSE).
